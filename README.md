# Digital patents: data pipeline and event study

This project prepares a patent-level dataset for an event study of the stock-market reaction to patent grants, with the longer-term aim of comparing digital-intensive and traditional inventions. It combines KPSS patent and CRSP identifiers, PatentsView patent metadata and text, SEC company identifiers, and Yahoo Finance prices in a local DuckDB database.

**Status: exploratory research in progress.** Patents are now linked to one candidate ticker per PERMNO (Steps 13.1-13.3), but these matches come from SEC and assignee names and have **not** been verified against CRSP or other independent security-name records. A digital-versus-traditional classification and a final event-study sample are not yet established in the notebook.

## Repository and data

- [`notebooks/01_load_kpss_uspto_data.ipynb`](notebooks/01_load_kpss_uspto_data.ipynb) contains the main loading, audit, crosswalk, and pilot analysis workflow.
- `data/patents_2010_2025.duckdb` is the intended local database. Data, extracted files, Parquet outputs, and DuckDB files are excluded from Git by [`.gitignore`](.gitignore); they are not included when cloning this repository.

### Data sources

| Source | Data used | Role |
| --- | --- | --- |
| [KPSS extended data](https://github.com/KPSS2017/Technological-Innovation-Resource-Allocation-and-Growth-Extended-Data) | `KPSS_2025`, `Match_patent_permco_permno_2025`, `Match_patent_cpc_2025` | Patent values and citations, CRSP identifiers, and CPC matches. |
| [PatentsView](https://patentsview.org/download/data-download-tables) | Patent, application, assignee, inventor, classification, abstract, claims, and brief-summary files | USPTO patent metadata and text enrichment. |
| [SEC company tickers](https://www.sec.gov/files/company_tickers.json) | Company name, CIK, and ticker | Candidate company and security matches for assignee names. |
| [Yahoo Finance](https://finance.yahoo.com/), via `yfinance` | Daily stock prices and S&P 500 benchmark | Market returns for the pilot event study. |

`PERMNO` identifies a CRSP security; `PERMCO` identifies a CRSP company. A CIK identifies an SEC filer, whereas a ticker identifies a traded security. `yahoo_ticker` is the SEC ticker adapted to Yahoo's symbol format, including replacing `.` with `-`. These identifiers are not interchangeable, and an SEC ticker or CIK match does not establish historical validity or availability of price data.

## Work completed so far

The notebook is an exploratory sequence, not a fully automated production pipeline. The numbered cells include diagnostics and fixes that depend on earlier cells and local files.

1. **Acquire and inspect inputs (steps 0-3).** Clone the KPSS extended-data repository, check the downloaded KPSS and manually obtained PatentsView archives, and inspect their contents. Extract the required CSV and TSV files locally; the database-loading cells search an `extracted` directory under the project.
2. **Load KPSS (steps 4-5).** Create the DuckDB database, load the raw firm and CPC matches, and create `kpss_10_25` by parsing dates and retaining grants from 2010 through 2025.
3. **Audit KPSS and USPTO inputs (steps 6-9.2.1).** Inspect schemas, identifiers, duplicates, date ranges, patent types, withdrawn status, and KPSS-to-raw-USPTO coverage.
4. **Load patent metadata and text (steps 9.3-9.7).** Load extracted non-text files; tables with a `patent_id` are joined to the KPSS sample, while lookup tables without it are loaded in full. Append available annual claims and brief-summary files separately, preserving their source year and file. Inspect annual coverage and investigate malformed text, including the 2021 brief-summary file.
5. **Inventory tables and load the market benchmark (steps 9.8 and preceding audit cells).** Inspect table schemas and row counts; download `^GSPC` and `SPY` prices and calculate daily returns in `yahoo_market_benchmark`.
6. **Build a pilot crosswalk and event study (steps 10-10.1).** Examine the top patenting firms, combine SEC name matches with manually specified pilot ticker mappings, and download prices. The pilot market model uses SPY's trading calendar and returns, maps grant dates to the next trading day, estimates alpha and beta over days -130 to -11 with at least 80 observations, and computes CARs for `[0, +1]` and `[-1, +1]`. It is an exploratory calculation, not a final validated result; saved output from earlier runs may use a different benchmark.
7. **Expand the candidate crosswalk (steps 10.2-10.3).** Inspect schemas and associate assignee names and types with SEC company names using normalized exact and core-token matching. Store matched and unmatched candidates in an assignee-level `crosswalk_permno_ticker`, along with observed PERMCO/PERMNO lists and primary-candidate flags. Step 13.1 later replaces this table (see below).
8. **Load stock prices and investigate coverage (steps 10.4-10.10).** Download adjusted-close histories using `yfinance`, calculate daily returns, inspect patent/identifier coverage, append additional tickers, and retry examples with missing histories. Step 10.4 defaults to the top 200 eligible tickers; later cells attempt additional downloads.
9. **Check duplicates (step 10.11).** Inspect duplicate ticker/date price rows, deduplicate prices when duplicates are found, and inspect patents with multiple candidate tickers.
10. **Repair and extend the assignee-level crosswalk (steps 12-12.26).** Inspect and describe the crosswalk, apply manual and SEC-directory recovery tiers for large assignees (subsidiaries, acquired firms, foreign listings), and report unmatched assignees. These manual mappings are hand-specified candidates and are not independently verified. The assignee-level totals double count patents (see the funnel below).
11. **Refresh the existing ticker crosswalk (steps 13.1-13.3).**
    - **13.1** refreshes patent counts and evidence coverage in the existing one-row-per-PERMNO `crosswalk_permno_ticker` after the 12 audited exclusions in Step 13.8. It preserves existing ticker matches and statuses; it does not rebuild candidates or reconsider ticker selection. It checks that excluded patents have no assignee evidence and that count changes match the audited exclusions.
    - **13.2** creates `permno_ticker_validity`, with date limits for each ticker. When several PERMNOs share a ticker (for example acquired firms mapped to the acquirer), the PERMNO still patenting the latest is treated as the owner and the others are excluded. Valid event dates run from the first Yahoo price date plus 190 days to the last price date minus 7 days.
    - **13.3** summarizes the patent funnel and ticker counts, and lists tickers that still need Yahoo prices.
12. **Require USPTO metadata (step 13.8).** Remove the 12 audited KPSS patents without a matching `g_patent` record from `kpss_10_25`; unexpected unmatched IDs stop the operation for review. Rerun Steps 13.1 and 13.2, then the eligibility summaries, to refresh derived results. Reloading KPSS in Step 5 restores the original records, so Step 13.8 must be rerun.
13. **Check prices and SPY coverage (step 13.9).** Report invalid prices, duplicates, unusual returns, missing stock dates and stored-return discrepancies. Recompute SPY returns from `close_px`, which Step 9.8 downloads with `auto_adjust=True`; the table itself does not record adjustment provenance. Count paired stock and SPY returns over `[-130,-11]` and `[-1,+1]` using consecutive SPY trading dates. Foreign trading calendars may differ, and flagged prices or returns are not automatically removed. This more stringent coverage check supersedes the preliminary Step 13.6 result.

## Patent funnel and ticker coverage

Counts were queried from the database on 2026-12-09. A patent has exactly one PERMNO in `kpss_10_25`, so the deduplicated rows below are counts of unique patents.

| Step / Filtering Stage | Unique Patents | % of Raw Sample | Notes |
| --- | ---: | ---: | --- |
| KPSS patent universe (`kpss_10_25` and `kpss_firm`) | 1,725,791 | 100.00% | Initial sample from KPSS, grants 2010-2025. Baseline before filtering to patents with US market-return data. |
| Matching assignees to Yahoo tickers using SEC EDGAR (old, before deduplication) | 1,928,890 (links, not unique patents) | 111.77% | Sum of `patent_count` in the old assignee-level crosswalk. A patent was counted once per assignee organization and once per ticker candidate, which duplicates patents and would duplicate pricing events. |
| Deduplicated: PERMNO has one candidate ticker | 1,539,840 | 89.23% | One ticker per PERMNO, not per assignee or PERMCO, because a patent can be claimed by multiple assignees. Only the first-listed assignee is used. |
| ... of which the ticker has Yahoo adjusted close prices | 1,064,192 | 61.66% | `accepted` matches. The remaining tickers need their prices downloaded. |
| ... of which the grant date is inside the ticker's date limits | 993,511 | 57.57% | Excludes predecessor PERMNOs of shared tickers and grants outside `valid_from` to `valid_to`. |

| PERMNO and ticker counts | Count |
| --- | ---: |
| PERMNOs in KPSS | 3,890 |
| PERMNOs with one candidate ticker | 1,698 |
| Distinct candidate tickers | 1,637 |
| Tickers with Yahoo adjusted close prices | 1,488 |
| Tickers still missing Yahoo prices | 149 |
| Ambiguous PERMNOs (tied or low share) | 10 |
| PERMNOs without any candidate (no SEC match, often private firms, universities and foreign companies) | 2,182 |

The next step is to download Yahoo adjusted close prices for the 149 missing tickers. The largest by patents include LG Electronics (`066570.KS`), Canon (`CAJ`), Qualcomm (`QCOM`), Alphabet (`GOOGL`), BMW (`BMWYY`) and Ericsson (`ERIC`).

## DuckDB table inventory

The following persistent tables were recorded in the notebook's inventory and later loading steps. Counts and contents depend on which cells were run and when; table creation and replacement can change them. Temporary tables created by diagnostics are not listed.

| Table | Contents and intended grain |
| --- | --- |
| `kpss_10_25` | KPSS observations for 2010-2025 grants: `patent_num`, `permno`, dates, `xi_nominal`, `xi_real`, and citations. A later cell adds `permco`; verify the current schema. |
| `kpss_firm` | Raw patent-to-CRSP identifiers: `patent_num`, `permco`, `permno`. |
| `kpss_cpc` | Raw KPSS patent-to-CPC matches: `patent_num`, `cpc`. |
| `g_patent` | PatentsView patent metadata, including `patent_id`, type, grant date, and title. |
| `g_application` | Application identifiers and filing information linked by `patent_id`. |
| `g_assignee_disambiguated` | Patent-assignee records, including organization, assignee type, and location. A patent can have multiple assignee rows. |
| `g_inventor_disambiguated` | Patent-inventor records and inventor location. A patent can have multiple inventor rows. |
| `g_location_disambiguated` | Location lookup keyed conceptually by `location_id`. |
| `g_patent_abstract` | Patent abstracts linked by `patent_id`. |
| `g_claims` | Claim text at claim grain, with source-file metadata; potentially many claims per patent. |
| `g_brf_sum_text` | Brief-summary text linked by patent, with source-file metadata. |
| `g_cpc_at_issue` | Patent CPC assignments at issue, potentially multiple rows per patent. |
| `g_cpc_current` | Current patent CPC assignments, potentially multiple rows per patent. |
| `g_cpc_title` | CPC class, subclass, and group titles; lookup, not a patent fact table. |
| `g_uspc_at_issue` | US patent classification assignments at issue. |
| `g_wipo_technology` | Patent-to-WIPO technology fields and sectors. |
| `crosswalk_permno_ticker` | One row per KPSS PERMNO (Step 13.1): candidate SEC company (`cik10`, `company_name`), `ticker`, `yahoo_ticker`, evidence counts (`cik_patents`, `evidence_patents`, `cik_share`) and `match_status`. It replaced the earlier assignee-level table of the same name. |
| `permno_ticker_validity` | One row per PERMNO (Step 13.2): first and last grant dates, Yahoo price window, shared-ticker status, `valid_from`, `valid_to` and `event_study_ready`. |
| `yahoo_stock_prices` | Yahoo stock-price observations at ticker/trading-date grain: `trade_date`, `yahoo_ticker`, `adj_close`, `volume` and `daily_return`. |
| `yahoo_market_benchmark` | Benchmark ticker/trading-date observations for `^GSPC` and `SPY`, including prices, volume, and daily return. |

### Table sizes

Queried from the database on 2026-12-09. Rows are records and columns are attributes, not counts of unique patents or firms.

| Table | Rows | Columns | Observation |
| --- | ---: | ---: | --- |
| `kpss_10_25` | 1,725,791 | 8 | Unique `patent_num`; includes the added `permco`. |
| `kpss_firm` | 3,831,908 | 3 | |
| `kpss_cpc` | 3,831,908 | 2 | |
| `g_patent` | 1,725,779 | 8 | |
| `g_application` | 1,725,779 | 6 | |
| `g_assignee_disambiguated` | 1,770,472 | 8 | A patent can have several assignee rows. |
| `g_inventor_disambiguated` | 5,528,669 | 7 | |
| `g_location_disambiguated` | 100,452 | 9 | |
| `g_patent_abstract` | 1,725,779 | 2 | |
| `g_claims` | 30,434,691 | 8 | |
| `g_brf_sum_text` | 1,725,745 | 4 | |
| `g_cpc_at_issue` | 8,440,043 | 9 | |
| `g_cpc_current` | 14,685,177 | 7 | |
| `g_cpc_title` | 271,366 | 6 | |
| `g_uspc_at_issue` | 2,166,258 | 6 | |
| `g_wipo_technology` | 2,729,469 | 5 | |
| `crosswalk_permno_ticker` | 3,890 | 17 | One row per PERMNO. |
| `permno_ticker_validity` | 3,890 | 14 | One row per PERMNO. |
| `yahoo_market_benchmark` | 8,552 | 5 | 4,276 rows each for `SPY` and `^GSPC`. |
| `yahoo_stock_prices` | 4,704,578 | 5 | 1,534 distinct tickers, 2009-01-02 to 2025-12-31. |

## Data dictionary

The following key attributes are based on the prepared research dictionary. Types describe the intended KPSS schema; inspect the current database for actual types and any changes caused by later notebook cells.

| Attribute | Table | Source | Description |
| --- | --- | --- | --- |
| `patent_num` (`BIGINT`) | `kpss_10_25` | KPSS | Patent number. This table selects patents with an issue date in 2010-2025. |
| `permno` (`BIGINT`) | `kpss_10_25` | KPSS / CRSP | Permanent CRSP identifier for an individual security. A company can have multiple securities, each with its own PERMNO. |
| `permco` (`BIGINT`) | `kpss_firm` | KPSS / CRSP | Permanent CRSP identifier for a company; links its securities at the company level. A later notebook cell also adds this field to `kpss_10_25`. |
| `issue_date` (`DATE`) | `kpss_10_25` | KPSS | Patent grant date, parsed from the source's `YYYYMMDD` representation. |
| `filing_date` (`DATE`) | `kpss_10_25` | KPSS | Patent application filing date, parsed from the source's `YYYYMMDD` representation. |
| `xi_nominal` (`DOUBLE`) | `kpss_10_25` | KPSS | KPSS nominal patent market-value estimate, supplied by the KPSS authors. |
| `xi_real` (`DOUBLE`) | `kpss_10_25` | KPSS | KPSS real patent market-value estimate, supplied by the KPSS authors; not recalculated from Yahoo prices here. |
| `cites` (`BIGINT`) | `kpss_10_25` | KPSS | Forward patent citations in the KPSS data. |
| `cpc` | `kpss_cpc` | KPSS | Cooperative Patent Classification code, part of an internationally compatible patent classification system. Check the loaded type with `DESCRIBE`. |
| `patent_id` | `g_patent` | PatentsView | Patent identifier used to associate PatentsView records with KPSS `patent_num` after compatible type conversion. This is a logical relationship, not an asserted database foreign-key constraint. |
| `patent_type` | `g_patent` | PatentsView | Patent category, such as design or reissue. |
| `patent_date` | `g_patent` | PatentsView | Patent grant date. |
| `num_claims` | `g_patent` | PatentsView | Number of patent claims. |
| `withdrawn` | `g_patent` | PatentsView | Withdrawal indicator; source values include `1` for withdrawn and `0` for not withdrawn. |
| `cpc_section` | `g_cpc_current` | PatentsView | CPC section: A human necessities; B operations and transport; C chemistry and metallurgy; D textiles and paper; E fixed constructions; F mechanical engineering, lighting, heating, weapons and blasting; G physics; H electricity; Y general tagging of new technological developments. |
| `disambig_assignee_organization` | `g_assignee_disambiguated` | PatentsView | Disambiguated organization name when the assignee is an organization. It is not by itself a verified CRSP company identifier. |
| `assignee_type` | `g_assignee_disambiguated` | PatentsView | Assignee category. The prepared dictionary lists 1 unassigned, 2 US company, 3 foreign company, 4 US individual, 5 foreign individual, 6 US federal government, 7 foreign government, 8 US county government, and 9 US state government. A leading `1` denotes part interest; check the applicable PatentsView release documentation before decoding. |
| `assignee_sequence` | `g_assignee_disambiguated` | PatentsView | Order in which an assignee appears in the patent file; the sequence begins at 0. Only `0` (first-listed assignee) is used as evidence for the ticker crosswalk. |
| `cik10` | `crosswalk_permno_ticker` | SEC EDGAR | Ten-digit SEC Central Index Key of the candidate company. Empty for manually mapped foreign listings that use a placeholder. |
| `ticker` | `crosswalk_permno_ticker` | SEC EDGAR | Candidate security symbol for the PERMNO from the SEC company ticker list, or from a manual mapping. Share-class symbols may include a dot. |
| `yahoo_ticker` | `crosswalk_permno_ticker` | Derived from SEC ticker | Candidate Yahoo Finance symbol: the notebook replaces dots with hyphens. This formatting conversion alone does not verify the security or its historical price coverage. |
| `cik_share` | `crosswalk_permno_ticker` | Derived | Share of the PERMNO's matched patents that point to the selected SEC company. |
| `match_status` | `crosswalk_permno_ticker` | Derived | `accepted` (one ticker with prices), `candidate_no_price_data`, `ambiguous_tied`, `ambiguous_low_share` (below 60%) or `no_candidate`. |
| `date_limit_status` | `permno_ticker_validity` | Derived | `unique_ticker`, `ticker_owner`, `predecessor_excluded` (another PERMNO owns the shared ticker) or `no_ticker`. |
| `valid_from`, `valid_to` | `permno_ticker_validity` | Derived | Grant dates for which the PERMNO's ticker can be used: first Yahoo price date plus 190 days, to last price date minus 7 days. |
| `event_study_ready` | `permno_ticker_validity` | Derived | True when the match is `accepted` and the ticker is unique or owned by the PERMNO. A patent is usable only if its grant date is also inside `valid_from` to `valid_to`. |
| `adj_close` | `yahoo_stock_prices` | Yahoo Finance via [`yfinance`](https://pypi.org/project/yfinance/) | Adjusted-close price returned by Yahoo Finance; used by the later price-loading step to calculate historical daily returns. |

### Derived event-study attributes

These are analytical concepts, not necessarily persisted database columns.

| Attribute | Description | Status |
| --- | --- | --- |
| `event_date` | First benchmark trading day on or after the patent's `issue_date`; this is trading day 0. | The pilot maps dates to a trading-day index, rather than storing an `event_date` column. |
| `event_window` | Range of trading days around day 0. The proposed short window is `[-1, +1]`; the proposed medium window is `[-5, +5]`. | The pilot calculates `[-1, +1]` and `[0, +1]`; `[-5, +5]` is planned, not implemented in the pilot. |

## Planned calculations

After validating patent-to-security matches and price coverage, the intended analysis is:

1. **Define events and windows.** Match each eligible grant to the first trading day on or after its issue date, then construct the proposed `[-1, +1]` and `[-5, +5]` trading-day windows.
2. **Calculate daily returns.** Use consecutive adjusted closes for each security and the corresponding market benchmark returns. Check that prices and returns cover both estimation and event windows.
3. **Estimate expected returns.** Fit a market model for each security/event using the benchmark. The existing pilot estimates `alpha` and `beta` over trading days `[-130, -11]`, requiring at least 80 valid observations.
4. **Calculate abnormal and cumulative abnormal returns.** For each event day, subtract the market-model expected return from the stock return; sum abnormal returns across the chosen window to obtain CAR. The pilot already calculates `[0, +1]` and `[-1, +1]`; the `[-5, +5]` calculation remains planned.
5. **Compare patent groups.** Develop and validate a digital-versus-traditional classification using CPC and potentially patent text, then compare event-study results and patent characteristics across groups. The classification and final comparisons remain to be designed and validated.

## Conceptual ERD

This is a **proposed logical view**, not a declaration of enforced DuckDB primary or foreign keys. Lines show possible joins, not verified one-to-one mappings. `patent_num` is generally numeric in KPSS, while PatentsView `patent_id` is text, so joins need compatible types and checked identifiers.

```mermaid
erDiagram
    KPSS_10_25 }o..o{ KPSS_FIRM : "patent_num + permno"
    KPSS_10_25 }o..o{ KPSS_CPC : "patent_num"
    KPSS_10_25 }o..o| CROSSWALK_PERMNO_TICKER : "permno"
    CROSSWALK_PERMNO_TICKER ||..|| PERMNO_TICKER_VALIDITY : "permno"
    KPSS_10_25 }o..o{ G_PATENT : "patent_num = patent_id"
    G_PATENT }o..o{ G_APPLICATION : "patent_id"
    G_PATENT }o..o{ G_PATENT_ABSTRACT : "patent_id"
    G_PATENT }o..o{ G_CLAIMS : "patent_id"
    G_PATENT }o..o{ G_BRF_SUM_TEXT : "patent_id"
    G_PATENT }o..o{ G_ASSIGNEE_DISAMBIGUATED : "patent_id"
    G_PATENT }o..o{ G_INVENTOR_DISAMBIGUATED : "patent_id"
    G_ASSIGNEE_DISAMBIGUATED }o..o{ G_LOCATION_DISAMBIGUATED : "location_id"
    G_INVENTOR_DISAMBIGUATED }o..o{ G_LOCATION_DISAMBIGUATED : "location_id"
    G_PATENT }o..o{ G_CPC_AT_ISSUE : "patent_id"
    G_PATENT }o..o{ G_CPC_CURRENT : "patent_id"
    G_CPC_AT_ISSUE }o..o{ G_CPC_TITLE : "CPC classification"
    G_CPC_CURRENT }o..o{ G_CPC_TITLE : "CPC classification"
    G_PATENT }o..o{ G_USPC_AT_ISSUE : "patent_id"
    G_PATENT }o..o{ G_WIPO_TECHNOLOGY : "patent_id"
    CROSSWALK_PERMNO_TICKER }o..o{ YAHOO_STOCK_PRICES : "yahoo_ticker"
    YAHOO_MARKET_BENCHMARK {
        varchar ticker
        date trade_date
        double daily_return
    }
```

The benchmark is used by trading date in the event study; it is not a company-to-ticker foreign key. The ticker for each patent comes from its KPSS `permno`. Assignee records were used only as evidence when building `crosswalk_permno_ticker` and are not a join path for patent events.

## Important limitations and next steps

- **Tickers are candidates, not verified identities.** The one-ticker-per-PERMNO table is built from SEC and assignee names, not from CRSP security names. A PERMNO is a security, but the SEC company is inferred from patent assignees; share classes, name changes and ownership changes can make the ticker wrong. Verify against independent, date-aware sources such as CRSP security name history before final use.
- **No backup of the old assignee-level crosswalk.** Step 13.1 replaced the previous `crosswalk_permno_ticker` and no copy was kept in the database. Steps 10.3-12.26 can rebuild it, but Step 13.1 cannot be rerun until they have. The funnel's 1,928,890 figure is the value recorded before the replacement.
- **First assignee only.** Using only `assignee_sequence = 0` avoids co-assignee contamination, but patents whose first assignee is not matched contribute no evidence, and PERMNOs with weak evidence are marked ambiguous or unmatched.
- **Shared tickers use a heuristic.** Predecessor PERMNOs (for example acquired firms) are excluded by treating the PERMNO that patents latest as the ticker's owner. This is not verified; some owners may be wrong (for example AVGO).
- **Known mapping errors.** The manual override for LG Electronics pairs `LPL` (LG Display's ADR) with the Korean listing `066570.KS`. The SEC placeholder CIK `0000000000` was used for foreign listings and is not a real identifier.
- **Prices are incomplete.** 149 candidate tickers still lack Yahoo adjusted close prices. A ticker having price rows also does not guarantee coverage around every grant date, so the date limits in `permno_ticker_validity` apply. Yahoo can return empty or incomplete histories; an empty response alone does not prove a security was delisted.
- **Matching all patents is a goal, not an established result.** 2,182 PERMNOs (about 5% of patents) have no candidate ticker. Do not invent identifiers to fill gaps; preserve unmatched and ambiguous cases and investigate them using authoritative, date-aware sources.
- **Text completeness needs review.** The annual text audit in step 9.5 checks 2010-2024, not 2025. The 2021 brief-summary repair uses line-based parsing despite multiline source text; validate the recovered full text and skipped lines before text analysis. Other parse errors or missing source files also need review.
- **Avoid row multiplication.** Patents can have multiple assignees, inventors, classifications, and claims. Joining these tables directly can duplicate patent rows; aggregate or select explicitly for each analysis. Count unique patents, not summed `patent_count` values.
- **Digital classification is planned.** CPC codes and text could support a documented classification, but the notebook does not yet implement a validated digital/traditional rule.

## Running locally

1. Clone this repository and open the main notebook in Jupyter or VS Code with a Python kernel. Install the packages used by the notebook: `duckdb`, `pandas`, `numpy`, `requests`, and `yfinance`; `pyarrow` is useful for Parquet operations. Git and internet access are needed for external downloads.
2. Obtain the KPSS and PatentsView files listed above. Place and extract them locally so the notebook's discovery cells find an `extracted` directory containing the required CSVs and TSVs, including yearly claims and brief-summary files. The raw-data check also looks under `data/raw`; paths depend on the notebook working directory.
3. Review the notebook before running cells in order. Setup and load cells create or replace tables, later cells can mutate or deduplicate them, and some diagnostic cells depend on variables from previous executions. Back up an existing database first; do not assume rerunning every cell is safe or idempotent.
4. Use the actual project database at `data/patents_2010_2025.duckdb`, not a placeholder such as `your_db.duckdb`. Allow substantial disk space and processing time for the patent text and price data.
5. Inspect the printed audits, failures, and database inventory after loading. Set a real contact in the SEC request User-Agent before accessing SEC data, and respect source terms and request limits.

## License

Repository code is covered by [`LICENSE`](LICENSE). External datasets and services have their own terms and should be cited separately.
