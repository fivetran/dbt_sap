# Decision Log

## History mode collapses to the active record version

Fivetran [history mode](https://fivetran.com/docs/core-concepts/sync-modes/history-mode) writes a new row for every version of a record, marks the current one `_fivetran_active = true`, and deletes the `_fivetran_deleted` column when a table converts.

Every staging model used to filter on `_fivetran_deleted` alone. On a history-mode table that column is gone, `fill_staging_columns` supplies it as null, and the filter passed every row. All historical versions reached the compatibility views, so row counts ran above the SAP source and the staging uniqueness tests failed.

Staging models now also filter on `coalesce(_fivetran_active, true)`. A table is only ever in one sync mode, so the column from the other mode is missing and coalesces to a pass. Soft-delete output is unchanged.

We chose to keep only the active version rather than model SAP history. Returning history would mean rebuilding the compatibility views as point-in-time queries, with as-of joins across tables whose validity windows move independently. The `marc` view alone joins seven tables that way. That is a far larger change than this fix, and it would alter the shape of every public model.

If you want historical SAP data, build it from the raw connector tables. If that is something you need from this package, please open an issue on our [package issue page](https://github.com/fivetran/dbt_sap/issues).

## The `hist_tax_factor` columns may come back empty

SAP stores `hist_tax_factor`, `hist_tax_factor1`, `hist_tax_factor2`, and `hist_tax_factor3` as raw bytes, and the `bsad`, `bsak`, `bsid`, and `bsik` compatibility views convert those bytes to text. Some warehouses allow that conversion only when the bytes spell valid text. These bytes often do not, and a single bad row fails the whole query, which made the views impossible to read.

On BigQuery, Fivetran uses `SAFE_CAST` on these four columns so invalid values return null rather than causing the query to fail. We chose potentially empty columns over unqueryable views. Valid values and all other columns are unaffected.

On Snowflake, Redshift, Databricks, and Postgres, these columns use plain `cast`. The BigQuery workaround is not applied because [`dbt.safe_cast`](https://docs.getdbt.com/reference/dbt-jinja-functions/cross-database-macros?version=2#safe_cast) compiles to `TRY_CAST` on Snowflake, which does not support `BINARY` inputs and causes the entire query to fail regardless of value. Plain `cast` has not been observed to fail on these destinations.

All four views apply this through the `safe_cast_bigquery` macro, so the BigQuery-only behavior lives in one place.

If you need these values, please open an issue on our [package issue page](https://github.com/fivetran/dbt_sap/issues). Returning them properly means decoding what SAP packs into the field, which is a larger change.
