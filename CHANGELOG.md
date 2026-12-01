# dbt_sap v0.11.1

[PR #67](https://github.com/fivetran/dbt_sap/pull/67) includes the following updates:

## Bug Fix
- **Case-insensitive SAP code comparisons**: SAP stores code fields in uppercase, but several models compared them to lowercase values, so the filters never matched. These comparisons now ignore case, which fixes the following end models.
  - `sap__fact_sales_order` is no longer empty. It now includes sales orders (`vbtyp = 'C'`) and returns (`vbtyp = 'H'`), and returns have negative `order_quantity` and `net_value`.
  - `sap__fact_purchasing_order` now subtracts credit postings (`shkzg = 'H'`), such as goods receipt reversals, from `purchasing_delivered_quantity`, `purchase_delivered_amount`, and `purchase_invoiced_amount`. The open, closed, and late metrics built from these columns now reflect the reversals too.
  - `sap__dim_material` now populates `material_description` and `material_type_description` with English descriptions (`spras = 'E'`).
  - `sap__dim_purchasing_order` now populates `purchasing_document_type_text`, `purchasing_document_category_txt`, and `purchasing_document_status_txt` with English descriptions.
  - `sap__dim_rejection_reason` now populates `rejection_reason_description` with English descriptions (`spras = 'E'`).
  - `sap__0fi_gl_10` now splits `debit_amount` and `credit_amount` correctly when the debit/credit indicator (`drcrk`) is uppercase. On Snowflake, it also returns correct `currency_type`, `fiscal_period`, `debit_amount`, `credit_amount`, `accumulated_balance`, and `turnover` values, because Snowflake returns unpivoted column names in uppercase.

## Contributors
- [@porkedchop](https://github.com/porkedchop) ([PR #63](https://github.com/fivetran/dbt_sap/pull/63)) — Bishop Kammeraad: Reported and fixed the lowercase SAP code comparisons.

# dbt_sap v0.11.0

[PR #65](https://github.com/fivetran/dbt_sap/pull/65) includes the following updates:

## Feature Update
- **Breaking change**: Raises the minimum dbt version to 1.10.0.
- Adds `dbt_utils.unique_combination_of_columns` tests to staging models. Each test uses the table's primary key from the SAP data dictionary, as documented in the [LeanX SAP table reference](https://leanx.eu/). If a test fails, please [open an issue](https://github.com/fivetran/dbt_sap/issues/new/choose).

# dbt_sap v0.10.0

[PR #64](https://github.com/fivetran/dbt_sap/pull/64) includes the following updates:

## Schema/Data Change (--full-refresh required after upgrading)
**2 total changes • 2 possible breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| [`bsak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsak)<br>(Breaking) | Changed field/model | `zollt`, `zolld`, `diekz`, `qsznr`, `lnran`, `zekkn`, `penlc1`, `penlc2`, `penlc3`, `penfc`, `penrc`, `pernr`, `vorgn`, `xesrd` hardcoded to blank/zero for cleared (non-archived) records | Populated from `BSEG`/`BKPF`, matching the pattern already used by `bsik` | Archived records from `stg_sap__bsak_bck` are unchanged, because the archive table doesn't have these columns. |
| [`bsak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsak)<br>[`bsik`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsik)<br>(Breaking) | Changed field/model | `kzbtr` cast as a string | `kzbtr` cast as `dbt.type_numeric()` | The string cast was a temporary union-compatibility workaround from the `bsik` release ([PR #57](https://github.com/fivetran/dbt_sap/pull/57)). |

# dbt_sap v0.9.1

[PR #61](https://github.com/fivetran/dbt_sap/pull/61) includes the following updates:

## Under the Hood
- Moves the `view` materialization for `int_cosp__acdoca_derived` from the model file to `dbt_project.yml`. The model still builds as a view, and you can override its materialization from your root `dbt_project.yml`, for example to a table on destinations that don't support views.

# dbt_sap v0.9.0

[PR #57](https://github.com/fivetran/dbt_sap/pull/57) includes the following updates:

## Schema/Data Change
**2 total changes • 0 possible breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| [`bsik`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsik) | New Compatibility View |  |  | Vendor Open Items - provides open (uncleared) vendor payables in the classic BSIK format, derived from `BSEG` vendor line items joined to `BKPF` headers. Complements `bsak` (cleared vendor items) the same way `bsid` complements `bsad` for customers. Needs the `BSEG` and `BKPF` tables to run. |
| [`stg_sap__bseg`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bseg)<br>[`stg_sap__bkpf`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bkpf) | New Columns |  | `stg_sap__bseg`: `diekz`, `esrnr`, `kzbtr`, `lnran`, `penfc`, `penlc1`, `penlc2`, `penlc3`, `pernr`, `qsznr`, `vorgn`, `zekkn`, `zolld`, `zollt`<br>`stg_sap__bkpf`: `penrc` | Adds 15 columns already synced from the source but not previously selected, so `bsik` can populate them from `BSEG`/`BKPF` instead of hardcoding blanks. |

# dbt_sap v0.8.3

## Bug Fix
- Fixes a Snowflake compile error in [`bsad`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsad), [`bsak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsak), and [`bsid`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsid) introduced in v0.8.2. `hist_tax_factor` casting now uses `SAFE_CAST` on BigQuery only and a plain `cast` elsewhere. See [DECISIONLOG](https://github.com/fivetran/dbt_sap/blob/main/DECISIONLOG.md) for more details.
- Fixes a Databricks query error (`CANNOT_PARSE_TIMESTAMP`) in [`sap__fact_purchasing_order`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__fact_purchasing_order) and other models that convert SAP `YYYYMMDD` date strings. With ANSI mode on, dates that are not valid `YYYYMMDD` (such as SAP's blank date `00000000`) failed the whole query. They now return null, matching the behavior on the other supported destinations.

# dbt_sap v0.8.2

[PR #54](https://github.com/fivetran/dbt_sap/pull/54) includes the following updates:

## Bug Fix
- Fixes a compile error in [`stg_sap__coep`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__coep) and [`stg_sap__prps`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__prps) when optional columns such as `_fivetran_sap_archived` are missing from the source. Both models now fill missing columns with null.
- Fixes a BigQuery query error in [`bsad`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsad), [`bsak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsak), and [`bsid`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsid). The four `hist_tax_factor` columns hold bytes that cannot always convert to a string. They now return null instead of failing the query. See [DECISIONLOG](https://github.com/fivetran/dbt_sap/blob/main/DECISIONLOG.md) for more details.
- Fixes a BigQuery query error in [`coss`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.coss). A hardcoded `decimal(16, 0)` cast made the view unreadable. It now uses the same numeric type as the rest of the model.

# dbt_sap v0.8.1

[PR #51](https://github.com/fivetran/dbt_sap/pull/51) includes the following updates:

## Feature Updates
- Adds DuckDB as a supported destination.

# dbt_sap v0.8.0

[PR #49](https://github.com/fivetran/dbt_sap/pull/49) includes the following updates:

## Schema/Data Change (--full-refresh required after upgrading)
**7 total changes • 4 breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ---------- | ----------- | -------- | -------- | ----- |
| **Breaking:**<br><br>All `compatibility_views` models | Schema | `<target_schema>`<br>`_sap_comp_views` | `<target_schema>`<br>`_sap` | Any downstream queries, BI tools, or other dbt projects that reference these models by their old schema will grow stale until updated to point at the new schema. |
| **Breaking:**<br><br>All `stg_sap__*` staging models | Schema | `<target_schema>`<br>`_sap` | `<target_schema>`<br>`_sap_source` | Same as above. |
| **Breaking:**<br><br>All `stg_sap__*` staging models | Row filter | All rows included | Soft-deleted rows are excluded | Removes deleted rows in staging and downstream so aggregations (for example `mchb.clabs`) are calculated from active records only. |
| **Breaking:**<br><br>All `stg_sap__*` staging models<br>[`sap__0material_attr`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__0material_attr)<br>[`sap__fact_sales_order`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__fact_sales_order)<br>[`int_sap__0fi_gl_10_sums`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__0fi_gl_10_sums) | Removed field | `_fivetran_deleted` | | Removes column from every model's output. The delete filter above still runs internally against the source column, so the output column would only ever read `false`. Removing it avoids persisting a column that can no longer carry information. |
| [`faglflext`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.faglflext)<br>[`anep`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.anep)<br>[`anlp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.anlp) | New Compatibility Views | | | Adds three new compatibility views: General Ledger Totals (`faglflext`, needs `ACDOCA`, `FINSC_LD_CMP`, `FINSC_LEDGER_REP` tables to run), Asset Line Items (`anep`, needs `ACDOCA`, `FINSC_LD_CMP`, `FINSC_LEDGER_REP` tables to run), and Asset Periodic Values (`anlp`, needs `FAAT_PLAN_VALUES` table + optional `ANLA` table for fixed asset dimensions). |
| [`stg_sap__anla`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__anla)<br>[`stg_sap__faat_plan_values`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__faat_plan_values) | New Staging/Tmp Models | | | Adds two new staging models (with corresponding `_tmp` models) supporting the `anlp` compatibility view: Asset Master (`ANLA`) and Asset Accounting Planned Values (`FAAT_PLAN_VALUES`). |
| [`stg_sap__acdoca`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__acdoca) | New Columns | | `afabe`, `anlgr`, `anlgr2`, `anln1`, `anln2`, `anbwa`, `awitgrp`, `awitem`, `bzdat`, `movcat`, `prec_awref`, `slalittype`, `subta`, `subta_rev`, `vorgn`, `xreversed`, `xreversing`, `xsettled`, `xsettling` | Adds 19 new asset-accounting columns used to build the `anep` and `faglflext` compatibility views. |

## Bug Fix
- Fixes case-sensitive string comparisons in `coss.sql` (the field-name-to-column dispatch logic, and the `set_to_zero`/`xcoss`/`mig_source`/`bstat`/`accasty` filters) and `faglflexa.sql` (the `bstat` filter) that compared against lowercase literals while the underlying SAP data uses uppercase codes. This caused rows to be silently dropped or amount fields to incorrectly fall through to `0`.

## Documentation
- Splits the staging and compatibility view YAML doc files into one file per model (previously grouped together), and simplifies the source YAML by removing redundant column-level documentation. Makes the docs easier to navigate for both humans and AI coding agents.


# dbt_sap v0.7.0

[PR #45](https://github.com/fivetran/dbt_sap/pull/45) includes the following updates:

## Schema/Data Change
**2 total changes • 0 breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ---------- | ----------- | -------- | -------- | ----- |
| [`bsak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsak) | New Compatibility View | | | Vendor Line Items Cleared/Archived - provides cleared and archived vendor payables, combining archived records from `BSAK_BCK` with cleared records derived from `BSEG`/`BKPF` |
| [`stg_sap__bsak_bck`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bsak_bck) | New Staging Model | | | Vendor Line Items archived backup staging model with vendor-specific fields including purchase order references (`ebeln`, `ebelp`), customs (`zollt`, `zolld`), withholding tax detail (`qsshb`, `qbshb`, `qsznr`, `qsfbt`), and penalty fields (`penlc1-3`, `penfc`, `penrc`) |

# dbt_sap v0.6.3

[PR #44](https://github.com/fivetran/dbt_sap/pull/44) includes the following update:

## Bug Fix
- Fixes a SQL compilation error on BigQuery in the `bsid` and `bsad` models to cast `_dataaging` to string to avoid datatype failures, ensuring consistent types regardless of how the source column is synced.


# dbt_sap v0.6.2

[PR #43](https://github.com/fivetran/dbt_sap/pull/43) includes the following updates:

## Documentation
- Adds missing, removes stale, and corrects column-level descriptions for the following models:
  - `marc`
  - `mchb`
  - `mkpf`
  - `mseg`
  - `sap__0fi_gl_14`
  - `sap__0material_attr`
  - `stg_sap__bseg`
  - `stg_sap__dd07l`
  - `stg_sap__dd07t`
  - `stg_sap__marc`
  - `stg_sap__mchb`
  - `stg_sap__mchp`

# dbt_sap v0.6.1

[PR #42](https://github.com/fivetran/dbt_sap/pull/42) includes the following updates:

## Bug Fix
- Fixes potential SQL compilation errors in `sap__fact_sales_order` and `sap__fact_purchasing_order` models caused by trailing commas when certain source table variables are disabled. These models now use leading comma formatting for all conditional field selections, ensuring successful compilation regardless of which `sap_using_*` variables are enabled or disabled.

# dbt_sap v0.6.0

## Schema/Data Change
**15 total changes • 0 breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ---------- | ----------- | -------- | -------- | ----- |
| [`bsad`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsad) | New Compatibility View | | | Customer Line Items Cleared/Archived - provides cleared and archived customer receivables |
| [`bsid`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.bsid) | New Compatibility View | | | Customer Line Items - provides open customer receivables and line item data |
| [`coep`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.coep) | New Compatibility View | | | Controlling Object Line Items - provides detailed line item data for controlling documents |
| [`cosp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.cosp) | New Compatibility View | | | Cost Object Line Items Summary - provides period-wise cost and quantity data for cost objects |
| [`stg_sap__t006`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t006) | New Staging Model | | | Unit of Measure staging model with 26 fields for currency and unit conversions |
| [`stg_sap__cosp_bak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__cosp_bak) | New Staging Model | | | Cost Object Line Items archive staging model with 154+ fields including period-based amounts |
| [`stg_sap__bsad_bck`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bsad_bck) | New Staging Model | | | Customer Line Items archived backup staging model |
| [`stg_sap__coep`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__coep) | New Staging Model | | | Controlling Object Line Items staging model |
| [`stg_sap__prps`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__prps) | New Staging Model | | |  Project System data staging model |
| [`stg_sap__bseg`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bseg) | New Columns | | **Tax & Localization**: `tax_country`, `tax_country1`, `tax_country2`, `tax_country3`, `hist_tax_factor`, `hist_tax_factor1`, `hist_tax_factor2`, `hist_tax_factor3`, `txdat_from`, `txdat_from1`, `txdat_from2`, `txdat_from3`<br><br>**Accounts & Budgeting**: `gkont`, `gkart`, `bdgt_account`, `ghkon`<br><br>**Payments & Currency**: `payt_rsn`, `rfccur`, `fcsl`, `lwsts`<br><br>**Document & Processing Attributes**: `_dataaging`, `buzei_sender`, `h_bstat` | Added 23 new columns for enhanced tax handling, budget accounting, and payment processing |
| [`stg_sap__acdoca`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__acdoca) | New Columns | | **Assignments & References**: `accas`, `paccas`, `co_accasty_n1`, `co_accasty_n2`, `co_accasty_n3`, `aworg`, `awref`, `co_refbz`, `co_refbz1`, `co_refbz2`, `co_refbz5`, `co_refbz6`, `co_refbz7`, `co_zlenr`, `logsysp`, `scope`, `pscope`<br><br>**Orders, Projects & Objects**: `aufnr`, `autyp`, `paufnr`, `pautyp`, `objnr_hk`, `paobjnr`, `ppaobjnr`, `xpaobjnr_co_rel`, `ps_posid`, `ps_pspid`, `pps_posid`, `pps_pspid`, `qmnum`<br><br>**Commercial Documents**: `ebeln`, `ebelp`, `zekkn`, `kdauf`, `kdpos`, `pkdauf`, `pkdpos`<br><br>**Materials, Plants & Resources**: `matnr`, `werks`, `lstar`, `plstar`, `pernr`<br><br>**Quantities & Currencies**: `quant1`, `quant2`, `quant3`, `qunit1`, `qunit2`, `qunit3`, `rbcur`, `rccur`, `rdcur`, `recur`, `rgcur`<br><br>**Additional Attributes**: `bwstrat`, `dabrz`, `erkrs`, `erlkz`, `gkoar`, `gkont`, `pbukrs`, `prodper`, `rbest`, `sgtxt`, `xsplitmod` | Added 64 new columns for controlling area assignments, cost objects, purchasing documents, and project system integration |
| [`stg_sap__bkpf`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__bkpf) | New Columns | | `belnr_sender`, `bukrs_sender`, `gjahr_sender`, `logsystem_sender` | Added 4 new sender-related columns for document traceability |
| [`stg_sap__finsc_cmp_versnd`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_cmp_versnd) | New Columns | | `field_name_refbz` | Added reference number field handling |
| [`stg_sap__tj01`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tj01) | New Columns | | `wtkat` | Added value category for enhanced system status classification |
| [`stg_sap__tka01`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tka01) | New Columns | | `xwbuk` | Added cross-company code posting indicator |

## Documentation
- Updates README with standardized Fivetran formatting.

## Under the Hood
- Creates the following compatibility view intermediate models to handle complex transformations:
  - COEP: `int_coep__acdoca_base`, `int_coep__acdoca_calculated`, `int_coep__acdoca_aggregated`, `int_coep__acdoca_final`, `int_coep__original`
  - COSP: `int_cosp__acdoca_base`, `int_cosp__acdoca_amounts`, `int_cosp__acdoca_timestamp`, `int_cosp__coep_derived`, `int_cosp__acdoca_derived`
- Adds new enable/disable variables for all new staging tables: `sap_using_t006`, `sap_using_cosp_bak`, `sap_using_bsad_bck`, `sap_using_coep`, `sap_using_prps`
- Enhances `remove_slashes_from_col_names` macro to support database reserved words handling by adding `reserved_word_list` parameter, ensuring proper quoting for columns that are reserved keywords

# dbt_sap v0.5.1

[PR #38](https://github.com/fivetran/dbt_sap/pull/38) includes the following updates:

## Under the Hood
- Removes redundant `sales_and_procurement_mandt_var` filter from sales and procurement intermediate models, as the SAP client filtering is already applied at the Fivetran connector level during data extraction. [See the "Configure Fivetran in SAP" section](https://fivetran.com/docs/connectors/databases/sap/sap-erp-hana/setup-guide#configurefivetraninsapoptional) of the Fivetran SAP ERP on HANA Setup Guide instructions for more details. 
- Removes `sales_and_procurement_mandt_var` variable documentation from README.

# dbt_sap v0.5.0

[PR #37](https://github.com/fivetran/dbt_sap/pull/37) includes the following updates:

## Features
  - Increases the required dbt version upper limit to v3.0.0


# dbt_sap v0.4.0
[PR #29](https://github.com/fivetran/dbt_sap/pull/29) includes the following updates:

## Feature and Schema/Data Changes
Introduced 6 new compatibility view models that replicate the structure and data of native SAP tables, enabling seamless migration and integration for existing SAP-based processes and reports. Additionally, added support for new upstream staging models used to support the compatibility view end models.

**38 total changes • 0 possible breaking changes**
| Data Model(s) | Change type | Old | New | Notes |
| ---------- | ----------- | -------- | -------- | ----- |
| [`coss`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.coss) | New model |  |  | Cost Object Summary (COSS) compatibility view - Provides period-wise cost and quantity data for cost objects from controlling documents. |
| [`faglflexa`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.faglflexa) | New model |  |  | Financial General Ledger Line Items (FAGLFLEXA) compatibility view - Provides detailed line item data from financial accounting documents. |
| [`marc`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.marc) | New model |  |  | Material Master Plant Data (MARC) compatibility view - Contains plant-specific material master data including MRP, procurement, and stock information. |
| [`mchb`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.mchb) | New model |  |  | Batch Stocks (MCHB) compatibility view - Contains batch-specific stock quantities and valuations for each material and storage location. |
| [`mkpf`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.mkpf) | New model |  |  | Material Document Header (MKPF) compatibility view - Contains header-level information for material documents from goods movements. |
| [`mseg`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.mseg) | New model |  |  | Material Document Line Items (MSEG) compatibility view - Contains detailed line item information for all material movement transactions. |
| [`stg_sap__acdoca`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__acdoca) | New model |  |  | Staging model for universal journal entries (`acdoca`). |
| [`stg_sap__finsc_cmp_versnd`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_cmp_versnd) | New model |  |  | Staging model for financial component version send (`finsc_cmp_versnd`). |
| [`stg_sap__finsc_ld_cmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_ld_cmp) | New model |  |  | Staging model for financial ledger component (`finsc_ld_cmp`). |
| [`stg_sap__finsc_ledger_rep`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_ledger_rep) | New model |  |  | Staging model for financial ledger reports (`finsc_ledger_rep`). |
| [`stg_sap__marc`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__marc) | New model |  |  | Staging model for material master plant data (`marc`). |
| [`stg_sap__matdoc`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__matdoc) | New model |  |  | Staging model for material documents (`matdoc`). |
| [`stg_sap__matdoc_extract`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__matdoc_extract) | New model |  |  | Staging model for material document extracts (`matdoc_extract`). |
| [`stg_sap__mchb`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__mchb) | New model |  |  | Staging model for batch stocks (`mchb`). |
| [`stg_sap__mchp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__mchp) | New model |  |  | Staging model for batch period stocks (`mchp`). |
| [`stg_sap__sapsll_clsnr`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_clsnr) | New model |  |  | Staging model for SAP special ledger country codes (`sapsll_clsnr`). |
| [`stg_sap__sapsll_maritc`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_maritc) | New model |  |  | Staging model for SAP special ledger material codes (`sapsll_maritc`). |
| [`stg_sap__sapsll_nosca`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_nosca) | New model |  |  | Staging model for SAP special ledger scale categories (`sapsll_nosca`). |
| [`stg_sap__sapsll_tunos`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_tunos) | New model |  |  | Staging model for SAP special ledger scale numbers (`sapsll_tunos`). |
| [`stg_sap__t000`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t000) | New model |  |  | Staging model for clients (`t000`). |
| [`stg_sap__tj01`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tj01) | New model |  |  | Staging model for system statuses (`tj01`). |
| [`stg_sap__tka01`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tka01) | New model |  |  | Staging model for controlling areas (`tka01`). |
| [`stg_sap__acdoca_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__acdoca_tmp) | New model |  |  | Temporary staging model for universal journal entries (`acdoca`). |
| [`stg_sap__finsc_cmp_versnd_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_cmp_versnd_tmp) | New model |  |  | Temporary staging model for financial component version send (`finsc_cmp_versnd`). |
| [`stg_sap__finsc_ld_cmp_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_ld_cmp_tmp) | New model |  |  | Temporary staging model for financial ledger component (`finsc_ld_cmp`). |
| [`stg_sap__finsc_ledger_rep_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__finsc_ledger_rep_tmp) | New model |  |  | Temporary staging model for financial ledger reports (`finsc_ledger_rep`). |
| [`stg_sap__marc_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__marc_tmp) | New model |  |  | Temporary staging model for material master plant data (`marc`). |
| [`stg_sap__matdoc_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__matdoc_tmp) | New model |  |  | Temporary staging model for material documents (`matdoc`). |
| [`stg_sap__matdoc_extract_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__matdoc_extract_tmp) | New model |  |  | Temporary staging model for material document extracts (`matdoc_extract`). |
| [`stg_sap__mchb_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__mchb_tmp) | New model |  |  | Temporary staging model for batch stocks (`mchb`). |
| [`stg_sap__mchp_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__mchp_tmp) | New model |  |  | Temporary staging model for batch period stocks (`mchp`). |
| [`stg_sap__sapsll_clsnr_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_clsnr_tmp) | New model |  |  | Temporary staging model for SAP special ledger country codes (`sapsll_clsnr`). |
| [`stg_sap__sapsll_maritc_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_maritc_tmp) | New model |  |  | Temporary staging model for SAP special ledger material codes (`sapsll_maritc`). |
| [`stg_sap__sapsll_nosca_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_nosca_tmp) | New model |  |  | Temporary staging model for SAP special ledger scale categories (`sapsll_nosca`). |
| [`stg_sap__sapsll_tunos_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__sapsll_tunos_tmp) | New model |  |  | Temporary staging model for SAP special ledger scale numbers (`sapsll_tunos`). |
| [`stg_sap__t000_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t000_tmp) | New model |  |  | Temporary staging model for clients (`t000`). |
| [`stg_sap__tj01_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tj01_tmp) | New model |  |  | Temporary staging model for system statuses (`tj01`). |
| [`stg_sap__tka01_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tka01_tmp) | New model |  |  | Temporary staging model for controlling areas (`tka01`). |

## Under the Hood
- Updated `quickstart.yml` to include all new staging model variables with proper uppercase source table names.
- Added all compatibility view models to the `public_models` configuration in `quickstart.yml`.
- Updated README documentation with new "Compatibility Views" section detailing all compatibility view models.
- Added 16 new `get_*_columns` macro files to support the new staging models.
- Created integration test seed files for all new staging models.
- Enhanced `src_sap.yml` and `stg_sap.yml` with documentation for new source tables and staging models.

## Contributors
[@fivetran-jacklowery](https://github.com/fivetran-jacklowery) ([PR #29](https://github.com/fivetran/dbt_sap/pull/29))


# dbt_sap v0.3.1

[PR #36](https://github.com/fivetran/dbt_sap/pull/36) includes the following updates:

## Documentation
- Updated the following column descriptions within the [sap__0fi_gl10](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__0fi_gl_10) model: `accumulated_balance` and `turnover`. 
  - `accumulated_balance` and `turnover` are both initially derived from the hslvt, tslvt, kslvt, and oslvt fields. They represent the balance carried forward from the previous fiscal year and are identical at the beginning of the first fiscal period. However, they diverge as subsequent transactions occur.
  - hslvt, tslvt, kslvt, and oslvt are intentionally duplicated and aliased as hsmvt, tsmvt, ksmvt, and osmvt for legacy compatibility purposes.

# dbt_sap v0.3.0

[PR #34](https://github.com/fivetran/dbt_sap/pull/34) includes the following updates:

## Schema and Data Changes **(--full-refresh required after upgrading)**
**97 total changes • 94 of which are breaking in the form of materialization updates**
| **Data Model** | **Change type** | **Old** | **New** | **Notes** |
| -------------- | --------------- | ------------ | ------------ | --------- |
|[stg_* ](https://github.com/fivetran/dbt_sap/tree/main/models/staging)(all staging models: 72)| Materialization | Table | View | These staging models are now views. Upon full refresh, the package should automatically drop the tables and recreate them as views. However, we recommend reviewing your schema and manually dropping any remaining staging models materialized as tables as they will no longer be updated in favor of the materialized views.|
| [int_*](https://github.com/fivetran/dbt_sap/tree/main/models/sales_and_procurement/star_schema/intermediate) (all sales and procurement intermediate models: 22) | Materialization | Table | Ephemeral |  These intermediate models are now views. We therefore recommend manually dropping all sap data model sales and procurement intermediate tables as they will no longer be updated in favor of the materialized views.|

## dbt Fusion Compatibility Updates
- Updated package to maintain compatibility with dbt-core versions both before and after v1.10.6, which introduced a breaking change to multi-argument test syntax (e.g., `unique_combination_of_columns`).
- Temporarily removed unsupported tests to avoid errors and ensure smoother upgrades across different dbt-core versions. These tests will be reintroduced once a safe migration path is available.
  - Removed all `dbt_utils.unique_combination_of_columns` tests.
  - Moved `loaded_at_field: _fivetran_synced` under the `config:` block in `src_sap.yml`

# dbt_sap v0.2.1
[PR #28](https://github.com/fivetran/dbt_sap/pull/28) includes the following updates:

## Under the Hood
- Updated the `table_variables` to uppercase source names, aligning with how they're represented in the Fivetran connector schema. This ensures the variables resolve correctly.

# dbt_sap v0.2.1-a1
[PR #28](https://github.com/fivetran/dbt_sap/pull/28) includes the following updates:

## Under the Hood
- Updated `table_variables` to capitalize source names, aligning with how they're represented in the connector schema. This ensures the variables resolve correctly.

# dbt_sap v0.2.0
[PR #25](https://github.com/fivetran/dbt_sap/pull/25) includes the following updates:

## Schema & Data Updates
**75 total changes • 4 possible breaking changes.**

| Data Model | Change Type | Old Name | New Name | Notes |
| --- | --- | --- | --- | --- |
| [`stg_sap__lfa1`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__lfa1) | New columns |  |  | Refer to the linked documentation for the full column list. |
| [`stg_sap__mara`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__mara) | New columns |  |  | Refer to the linked documentation for the full column list. |
| [`stg_sap__t001`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t001) | New columns |  |  | Refer to the linked documentation for the full column list. |
| [`stg_sap__t001w`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t001w) | New columns |  |  | Refer to the linked documentation for the full column list. |
| [`sap__dim_customer`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_customer) | New model |  |  | Dimension model for SAP customers (`kna1`). |
| [`sap__dim_material`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_material) | New model |  |  | Dimension model for SAP materials (`mara`). |
| [`sap__dim_plant`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_plant) | New model |  |  | Dimension model for SAP plants (`t001w`). |
| [`sap__dim_purchasing_order`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_purchasing_order) | New model |  |  | Dimension model for purchasing orders (`ekko`). |
| [`sap__dim_purchasing_organization`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_purchasing_organization) | New model |  |  | Dimension model for purchasing organizations (`t024e`). |
| [`sap__dim_rejection_reason`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_rejection_reason) | New model |  |  | Dimension model for sales order rejection reasons (`tvag`). |
| [`sap__dim_vendor`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__dim_vendor) | New model |  |  | Dimension model for vendors (`lfa1`). |
| [`sap__fact_purchasing_order`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__fact_purchasing_order) | New model |  |  | Fact model for purchasing order data (`ekko`, `ekpo`, `eket`). |
| [`sap__fact_sales_order`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.sap__fact_sales_order) | New model |  |  | Fact model for sales order data (`vbak`, `vbap`). |
| [`int_sap__company`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__company) | New model |  |  | Intermediate model for companies (`t001`). |
| [`int_sap__customer`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__customer) | New model |  |  | Intermediate model for customers (`kna1`). |
| [`int_sap__material`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__material) | New model |  |  | Intermediate model for materials (`mara`). |
| [`int_sap__material_type`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__material_type) | New model |  |  | Intermediate model for material types (`t134`). |
| [`int_sap__plant`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__plant) | New model |  |  | Intermediate model for plants (`t001w`). |
| [`int_sap__purchasing_document_category`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_category) | New model |  |  | Intermediate model for purchasing doc categories (`dd07l`). |
| [`int_sap__purchasing_document_header`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_header) | New model |  |  | Intermediate model for purchasing document headers (`ekko`). |
| [`int_sap__purchasing_document_history`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_history) | New model |  |  | Intermediate model for purchasing document history (`ekbe`). |
| [`int_sap__purchasing_document_item`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_item) | New model |  |  | Intermediate model for purchasing document items (`ekpo`). |
| [`int_sap__purchasing_document_overview`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_overview) | New model |  |  | Intermediate model for rollup of `int_sap__purchasing_document_history`. |
| [`int_sap__purchasing_document_schedule_line`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_schedule_line) | New model |  |  | Intermediate model for purchasing schedules (`eket`). |
| [`int_sap__purchasing_document_schedule_total`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_schedule_total) | New model |  |  | Intermediate model for rollup of `int_sap__purchasing_document_schedule_line`. |
| [`int_sap__purchasing_document_status`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_status) | New model |  |  | Intermediate model for purchasing document statuses (`dd07l`). |
| [`int_sap__purchasing_document_type`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_document_type) | New model |  |  | Intermediate model for purchasing doc types (`t161`). |
| [`int_sap__purchasing_group`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_group) | New model |  |  | Intermediate model for purchasing groups (`t024`). |
| [`int_sap__purchasing_organization`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__purchasing_organization) | New model |  |  | Intermediate model for purchasing organizations (`t024e`). |
| [`int_sap__sales_document_header`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__sales_document_header) | New model |  |  | Intermediate model for sales document headers (`vbak`). |
| [`int_sap__sales_document_header_status`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__sales_document_header_status) | New model |  |  | Intermediate model for sales doc header statuses (`vbuk`). |
| [`int_sap__sales_document_item`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__sales_document_item) | New model |  |  | Intermediate model for sales document items (`vbap`). |
| [`int_sap__sales_document_item_status`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__sales_document_item_status) | New model |  |  | Intermediate model for sales doc item statuses (`vbup`). |
| [`int_sap__sales_document_rejection_reason`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__sales_document_rejection_reason) | New model |  |  | Intermediate model for sales rejection reasons (`tvag`). |
| [`int_sap__vendor`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.int_sap__vendor) | New model |  |  | Intermediate model for vendors (`lfa1`). |
| [`stg_sap__dd07l`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__dd07l) | New model |  |  | Staging model for domain values (`dd07l`). |
| [`stg_sap__dd07t`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__dd07t) | New model |  |  | Staging model for domain value descriptions (`dd07t`). |
| [`stg_sap__ekbe`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekbe) | New model |  |  | Staging model for purchasing document history (`ekbe`). |
| [`stg_sap__eket`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__eket) | New model |  |  | Staging model for purchasing schedule lines (`eket`). |
| [`stg_sap__ekko`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekko) | New model |  |  | Staging model for purchasing document headers (`ekko`). |
| [`stg_sap__ekpo`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekpo) | New model |  |  | Staging model for purchasing document items (`ekpo`). |
| [`stg_sap__makt`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__makt) | New model |  |  | Staging model for material descriptions (`makt`). |
| [`stg_sap__t001w`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t001w) | New model |  |  | Staging model for plants (`t001w`). |
| [`stg_sap__t024`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t024) | New model |  |  | Staging model for purchasing groups (`t024`). |
| [`stg_sap__t024e`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t024e) | New model |  |  | Staging model for purchasing organizations (`t024e`). |
| [`stg_sap__t134`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t134) | New model |  |  | Staging model for material types (`t134`). |
| [`stg_sap__t134t`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t134t) | New model |  |  | Staging model for material type descriptions (`t134t`). |
| [`stg_sap__t161`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t161) | New model |  |  | Staging model for purchasing document types (`t161`). |
| [`stg_sap__t161t`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t161t) | New model |  |  | Staging model for purchasing document type descriptions (`t161t`). |
| [`stg_sap__tvag`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tvag) | New model |  |  | Staging model for sales document rejection reasons (`tvag`). |
| [`stg_sap__tvagt`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tvagt) | New model |  |  | Staging model for rejection reason descriptions (`tvagt`). |
| [`stg_sap__vbak`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbak) | New model |  |  | Staging model for sales document headers (`vbak`). |
| [`stg_sap__vbap`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbap) | New model |  |  | Staging model for sales document items (`vbap`). |
| [`stg_sap__vbuk`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbuk) | New model |  |  | Staging model for sales document header status (`vbuk`). |
| [`stg_sap__vbup`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbup) | New model |  |  | Staging model for sales document item status (`vbup`). |
| [`stg_sap__dd07l_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__dd07l_tmp) | New model |  |  | Temporary model for domain values (`dd07l`). |
| [`stg_sap__dd07t_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__dd07t_tmp) | New model |  |  | Temporary model for domain value descriptions (`dd07t`). |
| [`stg_sap__ekbe_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekbe_tmp) | New model |  |  | Temporary model for purchasing document history (`ekbe`). |
| [`stg_sap__eket_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__eket_tmp) | New model |  |  | Temporary model for purchasing schedule lines (`eket`). |
| [`stg_sap__ekko_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekko_tmp) | New model |  |  | Temporary model for purchasing document headers (`ekko`). |
| [`stg_sap__ekpo_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__ekpo_tmp) | New model |  |  | Temporary model for purchasing document items (`ekpo`). |
| [`stg_sap__makt_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__makt_tmp) | New model |  |  | Temporary model for material descriptions (`makt`). |
| [`stg_sap__t001w_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t001w_tmp) | New model |  |  | Temporary model for plants (`t001w`). |
| [`stg_sap__t024_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t024_tmp) | New model |  |  | Temporary model for purchasing groups (`t024`). |
| [`stg_sap__t024e_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t024e_tmp) | New model |  |  | Temporary model for purchasing organizations (`t024e`). |
| [`stg_sap__t134_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t134_tmp) | New model |  |  | Temporary model for material types (`t134`). |
| [`stg_sap__t134t_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t134t_tmp) | New model |  |  | Temporary model for material type descriptions (`t134t`). |
| [`stg_sap__t161_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t161_tmp) | New model |  |  | Temporary model for purchasing document types (`t161`). |
| [`stg_sap__t161t_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__t161t_tmp) | New model |  |  | Temporary model for purchasing document type descriptions (`t161t`). |
| [`stg_sap__tvag_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tvag_tmp) | New model |  |  | Temporary model for sales document rejection reasons (`tvag`). |
| [`stg_sap__tvagt_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__tvagt_tmp) | New model |  |  | Temporary model for rejection reason descriptions (`tvagt`). |
| [`stg_sap__vbak_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbak_tmp) | New model |  |  | Temporary model for sales document headers (`vbak`). |
| [`stg_sap__vbap_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbap_tmp) | New model |  |  | Temporary model for sales document items (`vbap`). |
| [`stg_sap__vbuk_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbuk_tmp) | New model |  |  | Temporary model for sales document header status (`vbuk`). |
| [`stg_sap__vbup_tmp`](https://fivetran.github.io/dbt_sap/#!/model/model.sap.stg_sap__vbup_tmp) | New model |  |  | Temporary model for sales document item status (`vbup`). |

## Breaking Changes
- **Consolidated `dbt_sap_source` into this package**  
  - All functionality from the [`dbt_sap_source`](https://github.com/fivetran/dbt_sap_source) package has been merged into this transformation package. The source package remains available but is no longer required when using this package.  
  > **If you have any reference to `fivetran/sap_source` in your `packages.yml`, it should be removed.**
- New columns were added to existing staging models, which may introduce breaking changes depending on your use case.

## Features
- **Added `sap_using_*` variables for modular staging**  
  - The package now supports `sap_using_*` variables, which are set to true by default, that will allow you to disable individual staging tables. This allows you to control which raw tables are processed based on the data available in your SAP extract. Example usage in `dbt_project.yml`:
  ```yaml
  vars:
    sap_using_vbap: false
    sap_using_ekko: false
  ```
  - See the [README](https://github.com/fivetran/dbt_sap/blob/main/README.md#disable-individual-sources) for more details.

- **Added variable `sales_and_procurement_mandt_var` to filter by client**  
  - This new variable `sales_and_procurement_mandt_var` enables filtering the new fact and dimension models (such as sales and purchasing documents) by SAP client (`mandt`). This is useful in multi-client SAP systems to isolate records for a specific client. Example usage:
  ```yaml
  vars:
    sales_and_procurement_mandt_var: ['100', '200', '300', '800'] # This sets the filter used in the sales_and_procurement models. The default is ['800'].
  ```
  - See the [README](https://github.com/fivetran/dbt_sap/blob/main/README.md#filter-the-data-you-bring-in-with-field-variable-conditionals) for more details.

[PR #26](https://github.com/fivetran/dbt_sap/pull/26) includes the following updates:

### Under the Hood - July 2025 Updates

- Updated conditions in `.github/workflows/auto-release.yml`.
- Added `.github/workflows/generate-docs.yml`.
- Added `+docs: show: False` to `integration_tests/dbt_project.yml`.
- Migrated `flags` (e.g., `send_anonymous_usage_stats`, `use_colors`) from `sample.profiles.yml` to `integration_tests/dbt_project.yml`.
- Updated `maintainer_pull_request_template.md` with improved checklist.
- Refreshed README tag block:
  - Standardized Quickstart-compatible badge set
  - Left-aligned and positioned below the H1 title.
- Updated Python image version to `3.10.13` in `pipeline.yml`.
- Updated `.gitignore` to exclude additional DBT, Python, and system artifacts.

[PR #10](https://github.com/fivetran/dbt_sap/pull/10) includes the following updates:

## Documentation
- Added Quickstart model counts to README. 
- Corrected references to connectors and connections in the README.

# dbt_sap v0.1.0  
🎉 This is the initial release of this package! 🎉

## 📣 What does this dbt package do?
- Provides recreations of the SAP extractor models to enable you to better understand your SAP data. The package achieves this by performing the following: 
    - Brings in essential master attribute tables like Company Code (`sap__0comp_code_attr`), Customer Master (`sap__0customer_attr`), Employee (`sap__0employee_attr`), G/L Account Number (`sap__0gl_account_attr`), Material Data (`sap__0material_attr`), and Vendor Number (`sap__0vendor_attr`).
    - Brings in general ledger models like General Ledger: Balances, Leading Ledger (`sap__0fi_gl_10`) and Line Items Leading Ledger (`sap__0fi_gl_14`).
    - Brings in master text models like Company Code (`sap__0comp_code_text`), Company (`sap__0company_text`), and Vendor (`sap__0vendor_text`).
- Produces modeled tables that leverage SAP data from [Fivetran's SAP connectors, like LDP SAP Netweaver](https://fivetran.com/docs/local-data-processing/requirements/source-and-target-requirements/sap-netweaver-requirements), [HVA SAP ECC](https://fivetran.com/docs/databases/sap-erp/high-volume-agent/hva-sap-ecc-hana) or [SAP ERP on HANA](https://fivetran.com/docs/databases/sap-erp/sap-erp-hana) and build off the output of our [SAP source package](https://github.com/fivetran/dbt_sap_source).
- Generates a comprehensive data dictionary of your source and modeled sap data through the [dbt docs site](https://fivetran.github.io/dbt_sap/).
 
For more information, refer to the [README](https://github.com/fivetran/dbt_sap/blob/main/README.md).
