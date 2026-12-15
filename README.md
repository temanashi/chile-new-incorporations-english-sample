# Chile New Company Incorporations in English: 1,665,169 Records, 2013–2026


Row-level Chilean company incorporation records in English: one row per incorporation, each with its RUT tax ID, legal name, registry dates, domicile (commune and region), company type, and declared capital in CLP with a USD reference conversion. Built from the official records of Chile's Registro de Empresas y Sociedades, published via datos.gob.cl under CC BY.

## What the full dataset adds

- **1,665,169 incorporation records** (this sample: 100 from October 2026) — registration dates **2013-05-02 to 2026-10-31** (162 months), all 16 regions and 346 communes, in the same 22-column English format as this sample.
- A unique RUT tax ID on every record, so monthly new incorporations are exact RUT diffs; declared capital in CLP with a USD reference conversion (Banco Central month-end rates, cross-checked 162/162 against SII tables).
- A data dictionary and a validation report with every release (row counts match the source archive exactly; 0 records dropped).

- **Full dataset ($59, one-time):** https://temanashi.gumroad.com/l/rdkpxn?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- **Monthly updates ($19/month):** https://temanashi.gumroad.com/l/ohedgo?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- **Free sample on Gumroad ($0, same records as here):** https://temanashi.gumroad.com/l/xiuhwx?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- **Buying more than one country?** The 6-country bundle (Japan · Chile · Brazil · Ukraine · France · Thailand; $354 separately) is $199: https://temanashi.gumroad.com/l/myfyi?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations

- **1,665,169 records**, registration dates **2013-05-02 to 2026-10-31** (162 months)
- **22 columns** with English names and definitions, plus a data dictionary with the original Spanish source field for each column
- **A unique RUT on every record** (1,665,169 distinct), so each incorporation is uniquely identified and monthly new incorporations are exact RUT diffs
- **All 16 regions, 346 communes**
- A validation report for every release, with row counts, missing-value rates, and check results

## Scope — read before use

- **Simplified regime only.** This dataset covers incorporations registered under Chile's Ley 20.659 simplified regime (the "empresa en un día" system). Companies incorporated through the traditional notarial route are not included. This is not a register of all Chilean companies.
- **Incorporation events only.** Each record is a company formation. Amendments, dissolutions, and current operating status are not included; the data cannot tell you whether a company is still active.
- **No industry field.** The source publishes no business-activity column, so the data cannot be filtered by sector.
- **Address depth is the commune.** Domicile is given at commune (municipality) and region level only — no street addresses, contact details, representatives, or shareholders.
- **Capital is the declared value at incorporation** in Chilean pesos, as published.
- **2026 is a partial year**, closed at 2026-10-31.
- **Company names are verbatim and untranslated.** For EIRL records (individual limited-liability enterprises), the legal name commonly includes the individual owner's personal name. These are public registry data published under CC BY; handle them under your own privacy obligations.

## Repository contents

| Path | Contents |
|---|---|
| `sample_100.csv` | Free sample: 100 records (UTF-8 CSV, 22 columns), registration dates in October 2026 |
| `data_dictionary.csv` | Every column defined, with its original Spanish source field and measured missing rate |
| `data_dictionary.md` | The same dictionary in readable form, with region and company-type tables and the commune normalization rules |
| `README.md` | This file |

The sample is systematically drawn from October 2026 (19,227 records ordered by registration date and record ID, taking every record at position floor(i × N / 100)) and uses the identical 22-column format as the full dataset. All 100 sample rows were verified against the full file.

## Quick start

```python
import pandas as pd

sample = pd.read_csv("sample_100.csv", dtype={"tax_id_rut": str})
print(sample.shape)  # (100, 22)

# Monthly incorporation counts (full dataset)
# df = pd.read_csv("chile_new_incorporations_en.csv", dtype={"tax_id_rut": str})
# monthly = df.groupby("period_iso").size()

# New incorporations between two releases = RUTs not seen before
# new = df_next[~df_next["tax_id_rut"].isin(df_prev["tax_id_rut"])]
```

Notes:

- Read `tax_id_rut` as a string: RUTs contain a hyphen and a check character (e.g. `76123456-K`), and one source record is published with RUT `0`.
- Dates are ISO `YYYY-MM-DD`. `period_iso` (`YYYY-MM`) is the registration month, ready for time-series grouping.
- Company names may contain commas; the CSV uses standard RFC 4180 quoting.
- The full CSV is approx. 425 MB (UTF-8, no BOM, LF line endings), sorted by `registration_date`, then `record_id`.

## Columns

| Column | Description |
|---|---|
| `record_id` | Source record identifier (unique) |
| `tax_id_rut` | Chilean tax ID (RUT) of the incorporated entity (unique; entity key) |
| `company_name` | Legal name (razón social) exactly as published, untranslated |
| `procedure_date` | Date of the first signature in the incorporation filing |
| `registration_date` | Date of the last signature, when the incorporation was registered; the reference date of the dataset |
| `tax_authority_approval_date` | Date approved by the Servicio de Impuestos Internos (SII) |
| `period_iso` | Registration month (YYYY-MM) |
| `incorporation_year` / `incorporation_month` | Calendar year / month of `registration_date` |
| `tax_commune` | Commune of the tax domicile (346 distinct values) |
| `tax_region_code` / `tax_region_name_en` | Region code (official numbering 1–16) and English region name, tax domicile |
| `company_type_code` / `company_type_en` | Company-type code as published (SpA / EIRL / SRL / SA / SCC / SCA / SCS / SAGR) and English label |
| `act_type_en` | Registry act type ("Incorporation" on every record) |
| `capital_clp` | Declared incorporation capital in Chilean pesos, as published |
| `capital_usd` | Reference USD conversion of `capital_clp` |
| `fx_rate_clp_usd` / `fx_date` | Banco Central de Chile month-end "dólar observado" rate behind the conversion, and its date |
| `registered_commune` | Commune of the registered domicile (blank on 0.32% of records, as in the source) |
| `registered_region_code` / `registered_region_name_en` | Region code and English name, registered domicile |

Full definitions, source fields, and missing rates: https://temanashi.pages.dev/en/data/chile-new-incorporations/dictionary/

## The numbers (2026-12-10 release)

- 1,665,169 records, 2013-05-02 – 2026-10-31 (162 months); 2026 is a partial year through October
- Monthly incorporations, January–October 2026: 16,404 to 19,815 per month (19,227 in October 2026)
- Company types: stock corporation (SpA) 62.819%, individual limited-liability enterprise (EIRL) 22.091%, limited liability company (SRL) 15.06%, five smaller types together 518 records
- Median declared capital in this file: CLP 1,500,000 (25th percentile CLP 1,000,000; 75th percentile CLP 5,000,000). This summarises the records in the file — declared capital at incorporation under the simplified regime — not Chilean companies as a whole
- Missing values: registered commune/region blank on 0.32% of records (5,335) and one blank company name; all other fields complete

## Validation

Every release ships with a validation report; the summary is published before you buy: https://temanashi.pages.dev/en/data/chile-new-incorporations/validation/

For the 2026-12-10 release: shipped row count matches the source archive exactly (1,665,169; no records dropped, corrected, or imputed); `record_id` and RUT unique on every record; exact duplicate rows 0; well-formed RUTs failing the mod-11 check digit 0; 0 ISO date parse failures; derived-column recompute mismatches 0; all 162 month-end FX rates cross-checked against the official SII tables (162 of 162 match); 0 out-of-dictionary category values. Source anomalies are shipped as published and counted: 1 record with RUT "0", 68 company names containing the source Excel error string "#¿NOMBRE?", 16 records with registry dates out of the usual order.

## How updates work

Every record carries a unique RUT, so new incorporations between releases are exactly the records whose RUT was not present in the previous release. Each release re-reads the full source archive, so source revisions to earlier records are absorbed. A release can surface late-registered records whose `registration_date` falls in an earlier month; use `registration_date` / `period_iso` to place them in time.

## Full dataset and updates

- Full dataset, 1,665,169 records ($59, one-time): https://temanashi.gumroad.com/l/rdkpxn?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- Monthly updates — new incorporations by RUT first appearance, plus the refreshed full dataset ($19/month): https://temanashi.gumroad.com/l/ohedgo?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- Free sample on Gumroad (same 100 records as this repository): https://temanashi.gumroad.com/l/xiuhwx?utm_source=github&utm_medium=readme&utm_campaign=chile-incorporations
- Product page: https://temanashi.pages.dev/en/data/chile-new-incorporations/
- Release history: https://temanashi.pages.dev/en/data/chile-new-incorporations/updates/

## Source and licence

Source: Registro de Empresas y Sociedades, Subsecretaría de Economía y Empresas de Menor Tamaño, Government of Chile, via datos.gob.cl (https://datos.gob.cl/dataset/registro-de-empresas-y-sociedades), distributed under the Creative Commons Attribution licence (CC BY).

Created from the Registro de Empresas y Sociedades annual CSV files with English translation of column names and categorical values, date reformatting to ISO format, commune spelling normalization, and derived columns added. Retain the attribution and indicate the changes when reusing, as CC BY requires.

出典：Registro de Empresas y Sociedades（Subsecretaría de Economía y Empresas de Menor Tamaño, チリ政府）、datos.gob.cl 経由（CC BY）。英語化・整形・派生項目の追加を行ったもの。

## Support

Questions about the dataset: message through Gumroad, or open an issue in this repository for documentation questions. The seller is Japan-based; replies in English may take some time depending on time zones.

---
