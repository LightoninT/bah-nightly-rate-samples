# BestAsiaHotels dated nightly-rate samples

An open dataset of saved nightly hotel-rate samples drawn from the
`asia-hotel-rankings` repository. This is a preparation package only: nothing
here has been uploaded to GitHub, Kaggle, Hugging Face or Zenodo. External
publication is a separate, human-approved step.

## What is in the package

- `bah-nightly-rate-samples.csv` — 583 saved nightly USD samples across 25 city
  slugs. Every row carries a date label copied verbatim from the source
  registry, the page reference date, the tax basis, the source method, the
  source URL and the attribution.
- `LICENSE.md` — the CC BY 4.0 attribution notice.
- `PUBLISH-DRAFTS.md` — unpublished title, description and step drafts for
  GitHub, Kaggle, Hugging Face and Zenodo.

No figures are generated here. The CSV is a reformatting of records already
present in `src/lib/ranking/klook-affiliates.ts` (`KLOOK_AFFILIATES`), using only
records that have a positive saved USD amount. No price, rating or review count
was added, estimated or recalculated.

## Source and method

The wording below is reused verbatim from the site's published method notes
(for example `src/i18n/data/en/cities/bangkok.ts` and `src/pages/about.astro`):

> We use the room categories, access and facility details each hotel publishes
> on its official page. Nightly figures are dated samples for 2 October 2026,
> before taxes and fees; converted currencies use the 2 October 2026 rate
> snapshot. We check published details and do not report stays.

The saved nightly amounts come from the Klook affiliate registry in the
repository. Its header states that the rates are dated samples, not live
quotes, and that the records, including affiliate links, were verified in
Travelpayouts. The provider and observation label are kept in the registry and
in this CSV; the rendered hotel cards show an indicative sample note instead.

- **Sample size:** 583 rows with a positive saved nightly USD amount, from 644
  registry records, covering 25 city slugs.
- **Dates:** `page_reference_date` is 2026-10-02, the single reference date
  published in the site's method notes. `sample_date_label` is the registry's
  own observation label, copied verbatim (for example `14 Oct 2026` or
  `7–8 Oct 2026`). `sample_date_iso` is filled only when a label is a single
  day with an explicit four-digit year; it is left empty for ranges and for
  labels without a year, so no year is invented.
- **Tax basis:** `before taxes and fees`.
- **Source method:** saved nightly rate in the repository's Klook affiliate
  registry, verified in Travelpayouts; room and location details checked
  against official hotel pages.
- **Stay declaration:** "We check published details and do not report stays."

## Fields

| Field | Meaning |
| --- | --- |
| `city_slug` | City key used by the site's data files. |
| `hotel_name` | Property name as used by the site. |
| `klook_name` | Listing name in the source registry; may differ from `hotel_name`. |
| `nightly_usd_sample` | Saved nightly amount in USD, before taxes and fees. Not a live quote. |
| `sample_date_label` | Observation label copied verbatim from the source registry. |
| `sample_date_iso` | ISO date, only for single-day labels with an explicit year; otherwise empty. |
| `page_reference_date` | The 2026-10-02 reference date used in the site's published method notes. |
| `tax_basis` | Always `before taxes and fees`. |
| `source_method` | How the sample was collected, as described above. |
| `source_url` | Source listing URL recorded in the repository. |
| `attribution` | Required attribution string for reuse. |
| `stay_declaration` | The site's no-stay statement, verbatim. |

## Licence and citation

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Reuse is allowed with attribution. Suggested citation:

> BestAsiaHotels (Lightonin Editorial Team). *Dated nightly-rate samples*,
> reference date 2 October 2026. CC BY 4.0.
> https://bestasiahotels.com/data/

See `LICENSE.md` for the notice.

## Limits

These are dated samples, not current availability or bookable prices. Taxes,
fees and cancellation terms are not included. No stay, visit or guest review is
claimed. Where the source registry flags a listing mismatch, that caveat stays
in the registry and should be checked before the data is reused as a property
description.
