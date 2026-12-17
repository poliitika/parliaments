# Parliamentary terms

[Production setup and examples: PHP · Node.js · Python](docs/USAGE.md)

`data/<country_code>.json` maps `terms` IDs to dates reported by the national legislature. `election_date`, when present, is polling day. Do not infer the legal duration of individual mandates from this dataset. [JSON Schema](terms.schema.json)

## Estonia (`ee`)

[Estonian snapshot](data/ee.json) · [Riigikogu API](https://api.riigikogu.ee/api/memberships) · [Election archive](https://www.valimised.ee/en/previous-elections)

The API covers terms VII–XV, not earlier legislatures. `ee:parliament:15` is the XV Riigikogu. The API's `memberships` endpoint returns terms and sessions, not individual members. Match each term to its Riigikogu election in the archive.

`start_date` and `end_date` preserve the API's `startDate` and `endDate` (the extent of its session calendar). These are not necessarily the first sitting or legal mandate boundaries. For example, the API starts term VII on 28 September 1992, while the [official history](https://www.riigikogu.ee/en/introduction-and-history/history-riigikogu/7th-riigikogu/) reports the first sitting on 5 October. An end date after `retrieved_on` is scheduled, not observed.

## Corrections

Optional `flags` describe open questions, not confirmed errors. [Report an issue, add a flag or submit a correction](docs/CONTRIBUTING.md).
