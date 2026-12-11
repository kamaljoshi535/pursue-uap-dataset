# PURSUE Declassified UAP Files: Open Index

A clean, machine-readable index of all **602 declassified U.S. government UAP (UFO)
records** released under the PURSUE program (Releases 1–9, May–December 2026),
compiled from the official [war.gov UAP database](https://www.war.gov/UFO/).

Browse every record with search, filters and source links in the
**[SkyLens UAP archive](https://skylens.yantraai.app/uap.html)**, or start with the
**[reading guide to the declassified UAP files](https://skylens.yantraai.app/declassified-ufo-files.html)**.

## What's in it

| | |
|---|---|
| Records | 602 |
| Releases | 9 (R01 2026-05-08 → R09 2026-12-11) |
| Formats | [CSV](data/pursue_uap_files.csv) · [JSON](data/pursue_uap_files.json) |
| File types | 416 PDF · 137 video · 30 image · 19 audio |
| Agencies | Department of War 386 · FBI 105 · NASA 40 · CIA 29 · Federal Aviation Administration 12 · Department of State 9 · local law enforcement 8 · others |

### Records per release

| Release | Date | Files |
|---|---|---|
| R01 | 2026-05-08 | 158 |
| R02 | 2026-05-22 | 64 |
| R03 | 2026-06-12 | 72 |
| R04 | 2026-07-10 | 40 |
| R05 | 2026-08-07 | 41 |
| R06 | 2026-09-18 | 75 |
| R07 | 2026-10-23 | 28 |
| R08 | 2026-11-20 | 43 |
| R09 | 2026-12-11 | 81 |

## Fields

| Field | Description |
|---|---|
| `record_id` | Stable ID added by this dataset: `<release>-<nnn>` in the official file order (e.g. `R01-001`). Always present and unique. |
| `official_id` | Record ID from the official source. **Empty for 76 records**, where the source supplies none. |
| `title` | Cleaned title. |
| `raw_title` | Title exactly as published in the official database. |
| `type` | `PDF`, `VID` (video), `IMG` (image) or `AUD` (audio). |
| `agency` | Originating agency as listed by the source. |
| `release` | PURSUE release (`R01`–`R09`). |
| `release_date` | Date the release was published (ISO 8601). |
| `dvids_video_id` | DVIDS video ID where the source provides one. |

## Quick start

```python
import pandas as pd

df = pd.read_csv("data/pursue_uap_files.csv")
print(df.groupby(["release", "type"]).size().unstack(fill_value=0))
print(df["agency"].value_counts())
```

## Limitations (read before analysing)

- **Release dates are publication dates, not sighting dates.** The index has no
  observation time or location fields, so it cannot be matched to satellite passes
  or other events without opening the underlying files.
- **A record is a file, not an incident.** One case can span several files, and one
  file can cover several cases. Counts measure the published archive, not UAP
  prevalence.
- 76 records have no official ID (see `official_id`); use `record_id` as the key.

## Source and licence

- **Source data:** U.S. government, [war.gov/UFO](https://www.war.gov/UFO/)
  ([official CSV](https://www.war.gov/Portals/1/Interactive/2026/UFO/uap-data.csv)).
  As a U.S. government work it is in the public domain.
- **This compilation** (cleaned titles, `record_id`, documentation) is released
  under [CC BY 4.0](LICENSE). Please credit
  "[SkyLens](https://skylens.yantraai.app/) PURSUE index" with a link.

## Citation

See [CITATION.cff](CITATION.cff), or:

> SkyLens (2026). *PURSUE Declassified UAP Files: Open Index* (v1.1, Releases 1–9).
> https://skylens.yantraai.app/uap.html

## Updates

New PURSUE releases are added to the SkyLens archive as they are published. This
repository is versioned per release batch; v1.0 covered R01–R08, v1.1 (2026-12-11) adds R09.
Existing `record_id`s never change; new releases get new IDs.

Maintained by [SkyLens](https://skylens.yantraai.app/), a free satellite tracker
and UAP records browser built by [YantraAI](https://www.yantraai.com/).
