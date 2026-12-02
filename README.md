# AI Citation Index (Australia)

Which websites do AI answer engines cite when Australians ask about answer engine optimisation (AEO), AI SEO and getting cited by ChatGPT? This repository holds the raw data, one CSV per edition, under CC BY 4.0. Editions so far: September and October 2026. There was no November 2026 edition.

Published by [AEO Services](https://aeoservices.com.au), a Brisbane-based answer engine optimisation practice. The write-up, charts and edition-by-edition analysis live at **[aeoservices.com.au/ai-citation-index-australia/](https://aeoservices.com.au/ai-citation-index-australia/)**.

## Headline numbers

| Edition | Engine(s) | Questions | Citations | Distinct domains | Top-5 domains' share |
|---|---|---|---|---|---|
| September 2026 | Perplexity Sonar | 29 | 580 | 382 | 8.1% |
| October 2026 | Perplexity Sonar (headline), plus OpenAI web search on the 10 hiring questions | 29 | 587 | 343 | 10.2% |

In both editions no domain dominates: the five most-cited domains hold about a tenth of all citations, and most domains are cited once. AEO Services itself was cited zero times in both editions; we publish that rather than hide it.

## The questions

29 fixed questions in four clusters, asked the same way in every edition:

- **hire** (10): someone choosing a provider, e.g. "best AEO agency in Australia", "AEO consultant Brisbane".
- **problem** (8): someone with the symptom, e.g. why a business is not showing up in ChatGPT answers.
- **howto** (6): someone trying to do it themselves.
- **tools** (5): someone comparing AI visibility tools.

The full list is in every CSV's `query` column.

## Columns

| Column | Meaning |
|---|---|
| `date` | Date the question was asked (UTC) |
| `engine` | Model or engine that answered, e.g. `perplexity/sonar` |
| `cluster` | hire / problem / howto / tools |
| `query` | The exact question asked |
| `rank` | Position of the citation in that answer's source list |
| `domain` | Cited domain, `www.` stripped |
| `url` | Cited URL as returned |
| `title` | Title as returned by the engine |

## Method and limits

- One API call per question per engine, the question sent exactly as written with no system prompt and no follow-ups.
- API answers are a proxy for the consumer apps, not identical to them. Each edition says which engines were used; second engines are reported separately, never mixed into the headline numbers.
- Single runs are noisy: between the September and October editions only 151 of 382 domains were cited again. Read movement between editions with care.

## How to cite

> AEO Services (2026). *AI Citation Index (Australia)*, October 2026 edition. https://aeoservices.com.au/ai-citation-index-australia/

Licence: [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, remix it, publish it; credit AEO Services and link the page above.
