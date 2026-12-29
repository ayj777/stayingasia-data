# StayingAsia data

Open datasets behind [stayingasia.com](https://stayingasia.com), a reference on how long a foreigner can actually stay in 21 Asian countries.

Everything here is generated from the same records the site publishes, at build time. Nothing is hand-maintained in this repo, and nothing here is a different version of the site.

## Files

| File | What it holds | Source of truth |
|---|---|---|
| `data/entry-rules-by-passport.json` | Entry rules for 21 Asian destinations, keyed by passport. Category, days on entry, extension, note, and the instrument that grants each rule. | Each destination's own published list or gazette |
| `data/long-stay-routes.json` | 114 long stay routes: country, route family, authority, last verified date, official page | Programme records on the site |
| `data/country-scores.json` | Two scores per country: ease of staying (`score`) and quality of life (`quality_of_life`), plus the component scores | Editorial scoring with published weights |

## Notes on the numbers

- `score` is ease of staying. `quality_of_life` is a separate scale. They are not comparable to each other and should not be added.
- `checked` and `verified` dates are the date the record was last read against its source, not the date it was written.
- Where a rule carries a figure that is reported but not confirmed, the record says so. Do not assume silence means confirmation.

## Live endpoints

- Entry rules: <https://stayingasia.com/entry/rules.json>
- Routes: <https://stayingasia.com/data/programmes.json>
- Scores: <https://stayingasia.com/data/rankings.json>
- MCP endpoint for assistants: <https://stayingasia.com/api/mcp/>
- Full corpus for retrieval: <https://stayingasia.com/llms-full.txt>

## Licence

CC BY 4.0. Use it, including commercially, with attribution to StayingAsia and a link to <https://stayingasia.com>. Suggested citation:

> StayingAsia, entry rules and long stay routes for 21 Asian countries, https://stayingasia.com, accessed YYYY-MM-DD.

## Corrections

Rules change. If something here is wrong or out of date, open an issue with the instrument that says otherwise. Corrections are logged on the site rather than made quietly.

This is a guide, not legal advice, and not a border decision.
