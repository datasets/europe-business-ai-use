Nearly a third of businesses in the EU, 32.5%, used artificial intelligence in 2026. A year earlier it was a fifth, and in 2021 one in 13. The figures cover businesses with ten or more staff in 34 European countries and leave out finance, farming, mining, health and education.

Updated annually. The newest year is 2026.

## What stands out

- **The Netherlands and Denmark lead with 59%.** Romania is lowest in the EU with 12%. The Netherlands jumped from 33% to 59% in a single year, the biggest rise of any country.
- **Small firms are where large ones were five years ago.** 29% of firms with 10 to 49 staff use AI. For firms with 250 or more it was 28% in 2021 and is 71% now.
- **Software and IT service firms use it most, at 80%.** Transport and storage is lowest, at 22%, just behind hotels and restaurants and construction.
- **Analysing text is the most common kind of AI, used by 21% of businesses.** Making pictures, video or sound is next at 19%. Only 2% use robots, drones or self-driving vehicles.

## Data

- `data/business-ai-use.csv`: share of businesses using AI, by country and year.
- `data/by-size.csv`: small, medium and large businesses.
- `data/by-industry.csv`: main industries since 2021, and finer ones for 2026.
- `data/by-kind.csv`: kinds of AI used.
- `data/by-purpose.csv`: what it is used for, such as marketing or accounting.

For people rather than businesses, see [generative AI use in Europe](https://datahub.io/core/generative-ai-use-europe).

## Caveats

- **Using AI can mean one tool in one office.** These are shares of firms, not of workers or of work done.
- **The question changed in 2025.** It added making pictures, video or sound, and began to mention generative AI. It was the same in 2025 and 2026. The added kind can't explain the rise since 2021: 23% of businesses used two or more kinds in 2026, three times the share using any at all in 2021.
- **There are no figures for 2022**, when the survey didn't ask about AI.
- **What AI is used for covers fewer countries in 2026.** Nine EU countries, including France, Italy and Denmark, have no figures, so don't compare that EU average with earlier years.
- **Industry figures for 2021 to 2025 are Eurostat's estimates**, converted to the industry classification used from 2026.
- **Some figures are shaky or missing.** The `status` column shows Eurostat's warnings, including breaks in the series in France and Sweden in 2023 and the Netherlands in 2025. Denmark's fall from 24% in 2021 to 15% in 2023 is not explained.

## Source and licence

Source: Eurostat, survey of ICT use in enterprises, tables on AI by [kind and size](https://doi.org/10.2908/ISOC_E_AITS), [industry](https://doi.org/10.2908/ISOC_E_AITN) and [purpose](https://doi.org/10.2908/ISOC_E_AIPS), last updated 15 December 2026, accessed 23 December 2026. They replace the older table isoc_eb_ai, which stops at 2025. See [how the survey works](https://ec.europa.eu/eurostat/cache/metadata/en/isoc_e_esms.htm). DataHub renamed the groups; Eurostat is not responsible for this version.

Licence: CC BY 4.0. Eurostat's [copyright notice](https://ec.europa.eu/eurostat/web/main/help/copyright-notice) allows reuse if the source is credited, but not commercial reuse of data for countries outside the EU, EFTA and the official candidates. There are none here.

## Upkeep

Living: a [monthly job](https://github.com/datasets/europe-business-ai-use/blob/main/.github/workflows/update.yml) checks Eurostat, which adds a year each December, or sometimes in January. The 2027 figures are due in December 2027.
