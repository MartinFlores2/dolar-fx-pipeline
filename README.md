# dolar-fx-pipeline

Medallion pipeline on Databricks: daily USD exchange rates (Argentina) from two public APIs, with incremental Silver, data quality tests and a scheduled job.

Built as a learning project during a Data Engineering bootcamp. Notebook comments are written in Spanish.

## Data

Five rate types: `oficial`, `blue`, `bolsa`, `contadoconliqui`, `cripto`.

| Source | What it provides | Used for |
|---|---|---|
| ArgentinaDatos | Full daily history (weekends and holidays are forward-filled by the source) | Backfill and priority source |
| DolarApi | Current values only | Daily ingestion |

## Architecture

```
APIs -> Bronze (Auto Loader) -> Silver (incremental MERGE) -> Gold (star schema) -> Tests
```

Schemas in Unity Catalog: `fx_bronze`, `fx_silver`, `fx_gold`, `fx_quality`.

- **Bronze** (`cotizaciones_raw`): raw JSON files ingested with Auto Loader (`availableNow`).
- **Silver**: incremental stream (`foreachBatch`) that cleans rows and writes with `MERGE` keyed on (`tipo`, `fecha`, `fuente`). A guard on the file modification time prevents older files from overwriting newer data. Invalid rows go to a quarantine table. A `reconstruir` widget drops Silver and its checkpoint and reprocesses everything from Bronze.
- **Gold**: star schema. The fact table has one row per (`tipo`, `fecha`), choosing the source by priority (ArgentinaDatos first, DolarApi second). Rebuilt fully on each run. Includes a view with the daily gap versus the official rate.
- **Date rule**: for DolarApi, the quote date is the Argentine day of `fechaActualizacion` (UTC converted to America/Argentina/Buenos_Aires). ArgentinaDatos dates are used as given.

## Data quality

Seven read-only tests (duplicates, valid prices, valid rate types, Silver/Gold reconciliation, orphan keys, freshness, and unknown anomalies). Results are appended to `fx_quality.test_resultados`.

217 historical rows where buy price is higher than sell price were reviewed and stored as a baseline in `fx_quality.anomalias_conocidas`. Tests fail only on anomalies outside that baseline. The notebook also runs "trap" checks that inject a defect and confirm each test detects it.

## Job

Databricks job running daily at 21:30 (America/Argentina/Buenos_Aires):

`ingest_dolarapi -> autoloader_bronze -> silver -> gold -> tests`

- Each task depends on the previous one, so a failure stops the chain instead of hiding it.
- Retries only on the network-dependent task.
- Max one concurrent run. Email notification on failure only.

## Repository layout

| Folder | Content |
|---|---|
| `00_setup` | Creates schemas and volume (safe to re-run) |
| `01_bronze` | DolarApi ingestion, ArgentinaDatos backfill, Auto Loader |
| `02_silver` | Incremental Silver |
| `03_gold` | Dimensions, fact table, views |
| `04_tests` | Baseline registration (run once) and quality tests |

## How to run

1. Run `00_setup`.
2. Run `01b_backfill_argentinadatos` once to load history.
3. Run the daily chain (or create the job): `01_ingest_dolarapi`, `01c_autoloader_bronze`, `02a_silver_cotizaciones`, `03a_gold_cotizaciones`, `04b_tests_calidad`.
4. First time only: run Silver with `reconstruir = true`, and run `04a_registrar_anomalias_conocidas` after reviewing the anomalies.

## Known limitations

- DolarApi returns current values only, so a missed day cannot be repaired from that source. ArgentinaDatos covers history.
- The business-day flag does not include Argentine holidays.
- Gold is a full rewrite on every run, not incremental.
- ArgentinaDatos forward-fills weekends and holidays, so those days are not real market quotes.
- The daily gap view only has rows for dates where an official rate exists.
- Intraday DolarApi values are replaced by ArgentinaDatos values for the same day.
- The two sources can differ for the same date (for example, `cripto` on 2026-11-29).
- The quality-test notebook includes the trap checks, which add a few seconds to each job run.

## Related

A previous project using official BCRA exchange rates: [bcra-fx-pipeline](https://github.com/MartinFlores2/bcra-fx-pipeline).
