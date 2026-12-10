# Data dictionary — Chile New Company Incorporations in English

22 columns. Missing rates measured on the full 1,665,169-record release (2026-12-10).

| column_name | definition | source_field_spanish | data_type | unit_or_format | missing_pct | notes |
|---|---|---|---|---|---|---|
| record_id | Source record identifier. | ID | integer | integer | 0.000 | Unique on every record. |
| tax_id_rut | Chilean tax ID (RUT, Rol Único Tributario) of the incorporated entity. Unique on every record; use it as the entity key and to detect new incorporations between releases. | RUT | string | NNNNNNNN-X (digits, hyphen, check character) | 0.000 | One record is published with RUT "0" and is shipped as published. |
| company_name | Legal name (razón social) exactly as published in the source, untranslated. | Razon Social | string | free text | 0.000 | EIRL names commonly include the individual owner's personal name (see README). 68 records contain the source Excel error string "#¿NOMBRE?" and 1 record is blank; both are shipped as published. |
| procedure_date | Procedure date: date of the first signature in the incorporation filing. | Fecha de actuacion (1era firma) | date | YYYY-MM-DD | 0.000 | Converted from the source DD-MM-YYYY format. |
| registration_date | Registration date: date of the last signature, when the incorporation was registered. This is the reference date of the feed; period_iso and the year/month columns derive from it. | Fecha de registro (ultima firma) | date | YYYY-MM-DD | 0.000 | Converted from the source DD-MM-YYYY format. |
| tax_authority_approval_date | Date the incorporation was approved by the Chilean tax authority (Servicio de Impuestos Internos, SII). | Fecha de aprobacion x SII | date | YYYY-MM-DD | 0.000 | Converted from the source DD-MM-YYYY format. |
| period_iso | DERIVED. Registration month of registration_date. | (derived from Fecha de registro) | string | YYYY-MM | 0.000 | Use for time-series grouping. The source Anio/Mes fields are not shipped: they disagree with the registration date on 161 / 969 records respectively, so year and month are always derived here. |
| incorporation_year | DERIVED. Calendar year of registration_date. | (derived) | integer | YYYY | 0.000 |  |
| incorporation_month | DERIVED. Calendar month of registration_date. | (derived) | integer | 1-12 | 0.000 |  |
| tax_commune | Commune (municipality) of the entity's tax domicile. Proper noun, spelling-normalized (normal case, restored accents, variant spellings merged); not translated. | Comuna Tributaria | category | text (346 distinct values) | 0.000 | Normalization rules and the full raw-to-normalized mapping are documented in the data dictionary notes. |
| tax_region_code | Region code of the tax domicile, official Chilean territorial numbering (1-16). | Region Tributaria | integer | 1-16 | 0.000 | Stable join key; see the region table in the data dictionary. |
| tax_region_name_en | DERIVED. English region name for tax_region_code. | (derived from Region Tributaria) | category | text | 0.000 | Spanish official names are listed in the data dictionary. |
| company_type_code | Company-type code as published in the source. | Codigo de sociedad | category | SpA / EIRL / SRL / SA / SCC / SCA / SCS / SAGR | 0.000 | Kept alongside the English label so no information is lost. |
| company_type_en | DERIVED. English company-type label for company_type_code. | (derived from Codigo de sociedad) | category | text | 0.000 | Spanish full names are listed in the data dictionary. |
| act_type_en | DERIVED. Type of registry act. Every record in this dataset is an incorporation. | (derived from Tipo de actuacion) | category | Incorporation | 0.000 | Source value is CONSTITUCIÓN on all records. |
| capital_clp | Declared incorporation capital in Chilean pesos, as published. | Capital | integer | CLP | 0.000 | Declared value at incorporation; nominal capitals (<= CLP 1,000) occur and are shipped as published. |
| capital_usd | DERIVED. capital_clp converted to US dollars at the month-end rate in fx_rate_clp_usd, rounded to cents. | (derived) | decimal | USD | 0.000 | Reference conversion only; the authoritative figure is capital_clp. 1,494 records with capital of a few pesos round to 0.00 at cent precision. |
| fx_rate_clp_usd | DERIVED. Banco Central de Chile 'dólar observado' rate (CLP per 1 USD): the last published rate of the registration month. Same rate for every record in a month. | (derived) | decimal | CLP per USD | 0.000 | The ECB publishes no CLP reference rate, so the Chilean central bank rate is used; see README for the retrieval and cross-check method. |
| fx_date | DERIVED. Date of the rate in fx_rate_clp_usd (the last publication day of the registration month). | (derived) | date | YYYY-MM-DD | 0.000 |  |
| registered_commune | Commune of the entity's registered domicile, spelling-normalized like tax_commune. Blank where the source publishes none. | Comuna Social | category | text | 0.320 | Blank on 0.320% of records, exactly as in the source. |
| registered_region_code | Region code (1-16) of the registered domicile. Blank where the source publishes none. | Region Social | integer | 1-16 | 0.320 | Blank on 0.320% of records, exactly as in the source. |
| registered_region_name_en | DERIVED. English region name for registered_region_code; blank when the code is blank. | (derived from Region Social) | category | text | 0.320 |  |
