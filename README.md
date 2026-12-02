# Official museum audio-guide languages

Which languages does each major museum's **official** audio guide speak? This dataset answers that for
74 museums in 15 cities (Amsterdam, Athens, Budapest, Florence, Jakarta, London, Madrid, New York, Paris, Rome, Tokyo, Turin, Vatican City, Venice, Vienna), one row per museum, each read from the
museum's own website and dated.

- File: [`audio-guide-languages.csv`](audio-guide-languages.csv) (UTF-8, comma-separated)
- Checked between 2026-10-14 and 2026-12-03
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

en 67, it 54, fr 50, de 47, es 47, zh 31, ja 24, ru 24, ko 20, pt 16, nl 11, uk 11, el 7, pl 6, ar 5

Leaving out each museum's own language (a third of the rows are Italian museums), the share of official guides that
offer each language outside its home countries: Italian 72% (outside Italy and the Vatican), French 72%, Spanish 69%,
German 66% (outside Germany and Austria). Every museum here that has an official guide offers English; the 7 with no
English are the 7 with no official guide at all.

## Visitor guides

Each row of the CSV links to a visitor guide with the wider context (photo rules, label languages, booking). By city:

- **Amsterdam**: [Amsterdam museums](https://talesof.app/museums/guides/amsterdam-museums) (Anne Frank House, Het Scheepvaartmuseum, Our Lord in the Attic, Rembrandt House Museum, Stedelijk Museum, Van Gogh Museum); [Rijksmuseum](https://talesof.app/museums/guides/rijksmuseum)
- **Athens**: [Athens museums](https://talesof.app/museums/guides/athens-museums) (Acropolis (archaeological site), Ancient Agora, Hadrian's Library, Roman Agora, Temple of Olympian Zeus); [Acropolis Museum](https://talesof.app/museums/guides/acropolis-museum); [National Archaeological Museum](https://talesof.app/museums/guides/national-archaeological-museum-athens)
- **Budapest**: [Budapest History Museum – Castle Museum](https://talesof.app/museums/guides/budapest-castle-museum); [Hungarian National Gallery](https://talesof.app/museums/guides/hungarian-national-gallery); [Hungarian National Museum](https://talesof.app/museums/guides/hungarian-national-museum); [Museum of Ethnography, Budapest](https://talesof.app/museums/guides/museum-of-ethnography-budapest); [Museum of Fine Arts, Budapest](https://talesof.app/museums/guides/museum-of-fine-arts-budapest)
- **Florence**: [Florence museums](https://talesof.app/museums/guides/florence-museums) (Basilica di Santa Croce, Boboli Gardens, Medici Chapels, Museo dell'Opera del Duomo, Palazzo Pitti, Palazzo Vecchio); [Galleria dell'Accademia](https://talesof.app/museums/guides/galleria-accademia); [Uffizi Galleries](https://talesof.app/museums/guides/uffizi)
- **Jakarta**: [National Museum of Indonesia](https://talesof.app/museums/guides/national-museum-of-indonesia)
- **London**: [British Museum](https://talesof.app/museums/guides/british-museum); [National Gallery](https://talesof.app/museums/guides/national-gallery-london); [Natural History Museum](https://talesof.app/museums/guides/natural-history-museum-london)
- **Madrid**: [Museo Nacional Thyssen-Bornemisza](https://talesof.app/museums/guides/museo-thyssen-bornemisza); [Museo Reina Sofía](https://talesof.app/museums/guides/reina-sofia)
- **New York**: [New York museums](https://talesof.app/museums/guides/new-york-museums) (9/11 Memorial & Museum, Guggenheim Museum, Neue Galerie, Whitney Museum of American Art); [The Metropolitan Museum of Art](https://talesof.app/museums/guides/met)
- **Paris**: [Paris museums](https://talesof.app/museums/guides/paris-museums) (Musée Jacquemart-André, Musée Rodin, Musée de l'Armée, Musée de l'Orangerie, Musée du quai Branly – Jacques Chirac, Musée national Picasso-Paris); [Louvre Museum](https://talesof.app/museums/guides/louvre); [Musée d'Orsay](https://talesof.app/museums/guides/orsay)
- **Rome**: [Rome museums](https://talesof.app/museums/guides/rome-museums) (Ara Pacis, Colosseum, Roman Forum and Palatine, MAXXI, Palazzo Doria Pamphilj, Pantheon, Villa Farnesina); [Capitoline Museums](https://talesof.app/museums/guides/musei-capitolini); [Galleria Borghese](https://talesof.app/museums/guides/galleria-borghese)
- **Tokyo**: [Tokyo museums](https://talesof.app/museums/guides/tokyo-museums) (National Museum of Nature and Science); [Tokyo National Museum](https://talesof.app/museums/guides/tokyo-national-museum)
- **Turin**: [Turin museums](https://talesof.app/museums/guides/turin-museums) (Mole Antonelliana: Museo Nazionale del Cinema, Musei Reali, Reggia di Venaria); [Museo Egizio](https://talesof.app/museums/guides/museo-egizio)
- **Vatican City**: [Vatican Museums](https://talesof.app/museums/guides/vatican)
- **Venice**: [Venice museums](https://talesof.app/museums/guides/venice-museums) (Ca' Rezzonico, Museo Correr, Peggy Guggenheim Collection); [Doge's Palace](https://talesof.app/museums/guides/doges-palace); [Gallerie dell'Accademia](https://talesof.app/museums/guides/gallerie-accademia-venezia)
- **Vienna**: [Vienna museums](https://talesof.app/museums/guides/vienna-museums) (Albertina, Leopold Museum, MAK, Schönbrunn Palace, Sisi Museum and Imperial Apartments (Hofburg), Wien Museum (Karlsplatz)); [Belvedere](https://talesof.app/museums/guides/belvedere); [Kunsthistorisches Museum](https://talesof.app/museums/guides/kunsthistorisches-museum)

## Caveats

Museums change their guides without notice. Before relying on a row, open `official_source`. Corrections
are welcome as issues or pull requests; please link the museum page that shows the change.

## Updates

Generated from the same data as the talesof.app page; this copy is refreshed when that data changes.
