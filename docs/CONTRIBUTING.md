# Correct a parliamentary term

Find the term in `data/<country_code>.json`. Election day, the first sitting and the legal start of a mandate are different events. Do not replace a calendar date with a different kind of date.

| Estonian fields | Evidence |
| --- | --- |
| ID suffix, `start_date`, `end_date` | [Riigikogu session calendar](https://api.riigikogu.ee/api/memberships): `number`, `startDate`, `endDate` respectively. |
| `election_date` | [Election archive](https://www.valimised.ee/en/previous-elections): the Riigikogu polling day for each term. |

See `ee:parliament:7` in the [snapshot](../data/ee.json) for a field-specific flag. Each entry in `flags` needs a nonblank English `comment` and `checked_on` (`YYYY-MM-DD`, last evidence check). An HTTPS `source` is required. Set `field` to `start_date`, `end_date` or `election_date` if present, or omit it for the whole record.

Open an issue with the ID and evidence, or commit a correction on a branch and open a pull request. Explain which date the source establishes. Update `checked_on` only after a recheck. Remove only resolved flags, omitting `flags` when empty. A note alone does not change `retrieved_on`.
