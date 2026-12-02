# Official museum audio-guide languages

Which languages does each major museum's **official** audio guide speak? This dataset answers that for
74 museums in 15 cities (Amsterdam, Athens, Budapest, Florence, Jakarta, London, Madrid, New York, Paris, Rome, Tokyo, Turin, Vatican City, Venice, Vienna), one row per museum, each read from the
museum's own website and dated.

- File: [`audio-guide-languages.csv`](audio-guide-languages.csv) (UTF-8, comma-separated)
- Checked between 2026-10-14 and 2026-12-02
- Licence: [CC BY 4.0](LICENSE). Credit: **Tales of Museums**, https://talesof.app/museums/guides/audio-guide-languages
- Readable table with notes, and visitor guides per museum: https://talesof.app/museums/guides/audio-guide-languages

## Cite

Tales of Museums (2026). *Official museum audio-guide languages* [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.24736113

## Columns

| Column | Meaning |
|---|---|
| `museum` | English name |
| `city`, `country` | City; ISO 3166-1 alpha-2 country code |
| `audio_guide_languages` | Language codes the official guide is fully available in (ISO 639; `yue` = Cantonese, `nl-sgn` = Dutch Sign Language), space-separated |
| `partial_languages` | Languages offered for only part of the guide |
| `price` | Price as published by the museum (empty = not stated) |
| `format` | `device` (rented handset), `phone` (visitor's own phone / app / web), `device-or-phone` |
| `checked_on` | Date the official page was last read |
| `guide_url` | Visitor guide on talesof.app with the wider context (photo rules, label languages, booking) |
| `official_source` | The museum's own page the row was read from |

An empty `audio_guide_languages` with no partial languages means the museum's site lists no audio guide.

## How often languages appear (full guides)

en 67, it 54, fr 50, de 47, es 47, zh 31, ja 24, ru 24, ko 20, pt 14, nl 11, uk 11, el 7, pl 6, ar 5

## Caveats

Museums change their guides without notice. Before relying on a row, open `official_source`. Corrections
are welcome as issues or pull requests; please link the museum page that shows the change.

## Updates

Generated from the same data as the talesof.app page; this copy is refreshed when that data changes.
