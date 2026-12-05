# Lower Mainland Market Data

Verified public aggregate market data for 11 Lower Mainland census subdivisions, derived from the Statistics Canada 2021 Census Profile.

## Public files

- `market-index.json`
- `cities/*.json`
- `neighbourhood/richmond/*`
- `streets/richmond/index.json`
- `streets/richmond/da-index.json`
- `streets/richmond/das/{DAUID}.geojson`

The Richmond street endpoints are derived solely from the Statistics Canada
2021 Road Network File. Mobile clients can load the small street and DA indexes
first, then request only the selected DA's road segments. The validated full
network remains in the private pipeline; all public DA relationships are
available through the partitioned files.

This repository contains only approved public JSON outputs and documentation. It does not contain pipeline source code, credentials, customer records, quotations, commissions, private sales data, or internal business processes.

## Update policy

Data is published only after the private pipeline completes validation successfully. If an update fails, no public commit is made and the last valid version remains available.

## Important limitations

- Census subdivision boundaries and official municipal types are preserved.
- Dwelling construction period is not the age of installed windows.
- Language rows represent separate Census concepts and must not be summed across concepts.
- Statistics Canada counts are independently rounded; component totals can differ slightly.
- These statistics support area-level planning only and must not be used to infer the language, ethnicity, income, or purchase intent of an individual household.

## Licence and attribution

See [DATA-LICENCE.md](DATA-LICENCE.md).
