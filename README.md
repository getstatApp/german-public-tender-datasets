# GetStat — European Public Procurement & Tender Data

GetStat builds structured datasets on European public procurement and tenders:
contract awards, winning contractors, buyers and contracting authorities, bid
competition, contract modifications and forward-looking renewal pipelines.

- **Website:** https://getstat.app
- **Free previews (every dataset):** https://getstat.app/free-data
- **Methodology & sources:** https://getstat.app/methodology

## Free sample datasets (CSV, CC BY 4.0)

Four ready-to-use aggregate datasets of German public contracts due for
re-tender in **2027–2028**. Each is an aggregate (counts by segment / region /
year). The row-level list — every contract with its buyer, current contractor
and exact end date — is the commercial product on getstat.app.

| File | What it covers | Rows | Germany-wide analysis |
|---|---|---|---|
| [`de_public_cleaning_waste_contracts_expiring_2027_2028.csv`](de_public_cleaning_waste_contracts_expiring_2027_2028.csv) | Cleaning & waste contracts ending 2027–2028, by category, state and year (1,384 cleaning + 666 waste) | 267 | [Reinigung](https://getstat.app/insights/reinigungsvertraege-deutschland-auslaufen-2027-2028) · [Entsorgung](https://getstat.app/insights/entsorgungsvertraege-deutschland-auslaufen-2027-2028) |
| [`de_public_electricity_gas_contracts_ending_2027_2028.csv`](de_public_electricity_gas_contracts_ending_2027_2028.csv) | Electricity, gas & heat supply contracts with last delivery year 2027–2028 (1,036), by energy type, state and year | 71 | [Strom & Gas](https://getstat.app/insights/strom-gas-vertraege-auslaufen-2027-2028) |
| [`de_public_security_contracts_ending_2027_2028.csv`](de_public_security_contracts_ending_2027_2028.csv) | Security & guarding contracts ending 2027–2028 (404), by service type, state and year | 65 | [Sicherheit](https://getstat.app/insights/security-vertraege-deutschland-auslaufen-2027-2028) |
| [`de_public_service_contracts_expiring_2027_2028.csv`](de_public_service_contracts_expiring_2027_2028.csv) | Combined service contracts (cleaning + security + waste), 2,485 total, by segment and federal state | 43 | [By federal state](https://getstat.app/de/vertraege) |

Columns are documented in each file's header row and on the linked analysis
pages. Why it matters: when a public contract runs out it is re-tendered — the
point at which a competitor can win the work. These counts show, per segment and
state, where and when that re-tender activity concentrates.

**Source & method:** built from the German national procurement notice service
(oeffentlichevergabe.de, CC0) and TED (EU Official Journal, reuse permitted).
One record per notice (largest lot); implausible values or durations and
already-expired records removed; Deutsche Bahn and nuclear-decommissioning
contracts excluded; natural persons and sole traders excluded (organisation-level
data only). Figures are computed from the snapshot, never typed by hand.

**Licence:** CC BY 4.0. Attribution: "GetStat (getstat.app), from
oeffentlichevergabe.de (CC0) and TED." The data describes public authorities and
contract counts only; it contains no personal data.

## Markets covered (9)

Germany, Austria, Poland, Czechia, Hungary, Slovakia, Romania, Bulgaria,
Croatia. Germany and Austria are also available in German: https://getstat.app/de

## Dataset families

| Family | What it contains |
|---|---|
| Award Intelligence | Every attributed award: winning contractor, identifier, value, buyer, region |
| Buyer & Authority Intelligence | Contracting authorities: who buys, how much, from whom, supplier concentration |
| Contractor Competitive Intelligence | Contractor profiles: awards, total/average value, buyers served, history |
| Consortium Intelligence | Joint awards (ARGE/consortia): cooperating companies and recurring partnerships |
| Market Overview | Market structure: awards and attributed value by year, region and procedure |
| Competition Intelligence | Bidder counts, single-bid share, competition by procedure over time |
| Contract Modifications | Post-award changes: what changed, when, stated reason, recurring patterns |
| Renewal Pipeline | Contracts and frameworks due for renewal in the coming window (refreshed) |
| Contract Starts | Contracts entering their mobilisation window — fresh starts to approach |

## Field dictionary (example: Award Intelligence)

| Field | Description |
|---|---|
| Date | Award publication date |
| Buyer | Contracting authority name |
| Buyer ID | Authority identifier |
| Contractor | Winning contractor (organisation) |
| Company identifier | Registry identifier, where resolved |
| City / Region | Place of performance |
| Value (EUR) | Awarded value |
| CPV | Procurement category code |

## Sources & methodology

Built from the EU TED procurement database and national procurement systems,
cross-matched against official company registers. Awards are attributed to the
winning contractor, identifiers normalised, and joint awards flagged. Natural
persons and sole traders are excluded before publication (organisation-level
data only). Each dataset ships with documented methodology, coverage dates,
limitations and a free preview.

## Example datasets

- Germany Construction Award Intelligence
- Germany Renewal Pipeline
- Austria All Sectors Complete Package
- Poland Construction Bid Intelligence

Browse the full catalogue: https://getstat.app/products
