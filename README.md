# Polk County Ingestion Pipeline

Loads residential sale records published by the
[Polk County Assessor](https://www.assess.co.polk.ia.us/cgi-bin/web/tt/infoqry.cgi?tt=downloads/res_sales_polk)
in Iowa into BigQuery for analysis. As of October 2026 the raw table holds 403,264 sales
from January 1990 through July 2026.

Terraform creates the Google Cloud infrastructure, and a Docker Compose container runs
the Python ingestion job, built with uv.

## How it works

1. Terraform creates a versioned Cloud Storage bucket, a `raw` BigQuery dataset for the
   loaded files, and one dataset per dbt layer for the models.
2. The ingestion job downloads each yearly sale file, from 1990 to the current year, and
   retries failed downloads.
3. It compares each file's MD5 hash with the copy in Cloud Storage and uploads only new or
   changed files.
4. It then reloads the 80-column `sales_raw` table in BigQuery from every CSV in the bucket.
5. dbt cleans the raw table and builds a star schema: `fct_sales_groups` (what each sale
   covers as a whole) and `fct_sales_single` (the residence on its main parcel), keyed on
   `sale_id`. Around them are `dim_sales` (each sale document's book and page, type,
   conditions, parties, and detached structures), parcel, parcel group, building, date, and
   code dimensions, and the parcel group bridges. It tests each layer.

## Star schema

The main marts and how they join. A sale can list several parcels, so `fct_sales_groups`
keys into a parcel group, and the bridges list each group's parcels. Solid lines join on
part of the child table's primary key, and dashed lines on another column.

```mermaid
erDiagram
    dim_sales ||--|| fct_sales_groups : "sale_id"
    dim_sales ||--|| fct_sales_single : "sale_id"
    dim_dates ||..o{ fct_sales_groups : "sale_date"
    dim_dates |o..o{ fct_sales_groups : "initial_entry_date"
    dim_dp_groups ||..|{ fct_sales_groups : "dp_group_id"
    dim_gp_groups |o..|{ fct_sales_groups : "gp_group_id"
    dim_dp_groups ||--|{ bridge_dp_groups : "group_id"
    dim_district_parcels ||--o{ bridge_dp_groups : "dp"
    dim_gp_groups ||--|{ bridge_gp_groups : "group_id"
    dim_geo_parcels ||--o{ bridge_gp_groups : "gp"
    dim_district_parcels ||..o{ fct_sales_single : "dp"
    dim_buildings |o..|{ fct_sales_single : "building_id"
    dim_district_parcels ||..o{ dim_buildings : "dp"
    dim_geo_parcels |o..o{ dim_district_parcels : "gp"

    fct_sales_groups {
        INT64 sale_id PK, FK
        STRING dp_group_id FK
        STRING gp_group_id FK
        DATE sale_date FK
        DATE initial_entry_date FK
        INT64 price_dollars
        INT64 total_full_assessment_dollars
        NUMERIC land_acres
    }
    fct_sales_single {
        INT64 sale_id PK, FK
        STRING dp FK
        STRING building_id FK
        INT64 bedrooms
        INT64 bathrooms
        NUMERIC total_living_area_sf
    }
    dim_sales {
        INT64 sale_id PK
        INT64 book
        INT64 pg
        INT64 instrument_id FK
        INT64 quality1_id FK
        STRING buyer
        STRING seller
    }
    dim_dates {
        DATE date_day PK
        INT64 year
        INT64 month
        STRING day_of_week_name
    }
    dim_dp_groups {
        STRING group_id PK
        INT64 dp_count
    }
    dim_gp_groups {
        STRING group_id PK
        INT64 gp_count
    }
    bridge_dp_groups {
        STRING group_id PK, FK
        STRING dp PK, FK
    }
    bridge_gp_groups {
        STRING group_id PK, FK
        STRING gp PK, FK
    }
    dim_district_parcels {
        STRING dp PK
        STRING gp FK
        STRING nbhd
        STRING address
        INT64 school_district_id FK
    }
    dim_geo_parcels {
        STRING gp PK
        STRING parcel_description
    }
    dim_buildings {
        STRING building_id PK
        STRING dp FK
        INT64 year_built
        INT64 grade_id FK
        INT64 condition_id FK
        DATE first_sale_date FK
        DATE last_sale_date FK
    }
```

The diagram shows the keys and a few other columns; `pnpm docs:serve` lists every column.
To keep it readable, it leaves out the 16 code lookup tables that the `_id` columns in
`dim_sales`, `dim_buildings`, and `dim_district_parcels` point to (instruments, grades,
conditions, and so on), and the links from `dim_buildings`' first and last sale dates to
`dim_dates`.

## Status

- Done: infrastructure, concurrent ingestion with change detection, the raw BigQuery load, dbt
  connection settings generated from Terraform outputs, a dry-run script that estimates a
  dbt model's BigQuery scan before it runs, and the dbt models: staging, intermediate
  cleanup, and the star schema.
- In numbers: 38 dbt models, 205 tests on keys, relationships, and values, enforced
  contracts on 32 models, and a freshness check on the source.
- Planned: an ingestion log table in BigQuery.

A 2,000-sale sample of the star schema was my final project for Harvard's CS50 Introduction
to Databases with SQL ([cs50_sql_final](https://github.com/RobLaughlin/cs50_sql_final)).
The star schema and its lineage are also on [rjln.dev](https://rjln.dev/#pipeline).

## Prerequisites

1. [Terraform](https://developer.hashicorp.com/terraform/install) version >= 1.2.0 Installed
2. An already existing [GCP Account](https://console.cloud.google.com/freetrial/)
3. [Google Cloud Cli](https://docs.cloud.google.com/sdk/docs/install-sdk) Installed
4. [Docker](https://docs.docker.com/get-started/get-docker/) with Compose v2 Installed
5. [Python 3](https://www.python.org/downloads/) Installed
6. [dbt Fusion](https://docs.getdbt.com/docs/fusion/install-fusion) 2.x Installed, which includes the BigQuery adapter
7. [Node.js](https://nodejs.org/en/download) with [pnpm](https://pnpm.io/installation) Installed (`corepack enable` or `npm install -g pnpm`), to run the project commands. Run `pnpm install` once to install Prettier, which formats the YAML, and the Husky git hooks.
8. [uv](https://docs.astral.sh/uv/getting-started/installation/) Installed, which the format and lint commands use to run ruff, sqlfluff, shellcheck and yamllint

## Instructions

1. Create a [GCP Project](https://console.cloud.google.com/projectcreate) and make note of the Project ID.
2. Enable the Google Compute Engine API for your project in the [GCP Console](https://console.developers.google.com/apis/library/compute.googleapis.com).
3. Run the following command: `gcloud auth application-default login` . If running on WSL2, append `--no-launch-browser` to the command. On Linux/WSL, the default ADC file is `~/.config/gcloud/application_default_credentials.json`; Terraform and local dbt use it automatically when no credential override is set.
4. `cd` into the `terraform` directory, set your `terraform.tfvars` variables using the `terraform.tfvars.example` template, and run `terraform init`.
5. Run `terraform plan` and if everything looks good to you, run `terraform apply` to create the GCP infrastructure. Infrastructure can be destroyed with `terraform destroy`. You can also use `terraform show` to show the current terraform state.
6. Run `pnpm run save-outputs` (`./scripts/save_outputs.sh`) to export Terraform outputs for ingestion and generate the local dbt profile and raw-source configuration.
7. Run `pnpm run ingest` (`./scripts/ingest.sh`) to run the ingestion script, which handles up to 8 yearly files at a time (`MAX_NUM_THREADS` in `ingestion/ingest.py`). It first runs `./scripts/build_image.sh`, which builds the ingestion image if it isn't built yet, and `./scripts/ingest.sh` then runs `./scripts/run_container.sh`, which starts the ingestion container if it isn't running. Both can also be run on their own. Since an existing image is never rebuilt, run `docker compose build` after editing `docker/Dockerfile`. Stop the container with `docker compose down`.
8. `cd` into the `dbt` directory and run `dbt deps` to install the dbt packages, then `dbt build` to load the seeds and build and test every model. Rows that fail a test are saved in the matching `_audit` dataset.
9. After editing a model, rebuild it and everything that uses it with `dbt build --select my_model+`. This doesn't rebuild the models it reads from, so if you edited more than one, run `dbt build`.
10. Run `pnpm docs:serve` to view the data descriptions: every model and column, where each column comes from, and the lineage from the raw table to the marts, in your browser.

## Commands

Run these from the repository root with `pnpm run <command>`. Extra arguments are passed on, e.g. `pnpm run format-dbt-sql models/marts`.

| Command                                                  | What it runs                                                                   |
| -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `save-outputs`, `build-image`, `run-container`, `ingest` | The matching script in `scripts/`                                              |
| `format`                                                 | Every formatter below, in turn                                                 |
| `format-dbt-sql`                                         | `dbt format` on the dbt models and analyses, with the style in `dbt/.sqlfluff` |
| `format-sql`                                             | sqlfluff on the SQL outside `dbt/`, with the style in `.sqlfluff`              |
| `format-python`                                          | ruff format on `ingestion/` and `scripts/`                                     |
| `format-terraform`                                       | `terraform fmt` on `terraform/`                                                |
| `format-yaml`                                            | Prettier on every `.yml` and `.yaml` file except `.prettierignore`             |
| `lint`                                                   | Every linter below, in turn                                                    |
| `lint-dbt-sql`                                           | `dbt lint` on the dbt SQL                                                      |
| `lint-sql`                                               | sqlfluff lint on the SQL outside `dbt/`                                        |
| `lint-python`                                            | ruff check on `ingestion/` and `scripts/`                                      |
| `lint-terraform`                                         | `terraform validate` (run `terraform init` first)                              |
| `lint-shell`                                             | shellcheck on `scripts/*.sh`                                                   |
| `lint-yaml`                                              | yamllint on the same YAML, with the rules in `.yamllint.yml`                   |
| `docs:generate`                                          | Generate dbt documentation from .yml descriptions                              |
| `docs:serve`                                             | Generate the dbt documentation, and then serve the dbt docs                    |
| `dbt:check`                                              | Checks whether the dbt models parse and compile                                |
| `check`                                                  | Runs `format`, then `lint`                                                     |
| `check:all`                                              | Runs `check`, then `dbt:check` and `docs:generate`                             |

Husky runs `pnpm run check` before every commit (`.husky/pre-commit`) and `pnpm run check:all` before every push (`.husky/pre-push`). Both stop if formatting changed any files, so you can review and commit them first. Only pushes run `dbt:check` and `docs:generate`, which may read BigQuery and so need the gcloud application-default credentials from step 3. Skip the hooks for one commit or push with `--no-verify`.
