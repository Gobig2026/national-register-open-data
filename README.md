# National Register of Historic Places open data

One free CSV of records from the US National Register of Historic Places: 99,881 rows, covering 99,845 listed records and 36 removed from the Register since 22 May 2026. Removals before that date are not in the file. Reference number, name, category, address, county, state, listing date, National Historic Landmark date, status, coordinates where public, Wikidata ID and nomination link.

Snapshot made 20 November 2026. The National Park Service spreadsheets it is built on run to 22 May 2026. Later listings and removals come from the National Park Service weekly lists, which run to 13 November 2026.

Browse every record as a page, map and trip on the site: [historicplacesatlas.com/map](https://historicplacesatlas.com/map). Each row's `atlas_url` links to its own page.

## Quick look

[places_sample.csv](places_sample.csv) has 50 listed, public rows (5 each from 10 states) so you can see the shape without downloading the 27 MB file. In Python:

```python
import pandas as pd
df = pd.read_csv("places.csv", encoding="utf-8-sig", dtype={"nrhp_reference": str})
df[(df.state == "Maine") & (df.category.str.lower() == "building")].shape
```

## File

[Download places.csv](https://raw.githubusercontent.com/Gobig2026/national-register-open-data/main/places.csv) (27 MB; UTF-8, comma separated, 18 columns). Columns are described in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

| | Rows |
|---|---|
| Listed | 99,845 |
| Removed from the Register (since 22 May 2026 only) | 36 |
| Location restricted (street, town, coordinates, Wikidata ID and nomination link left blank) | 5,696 |
| With coordinates | 92,619 |
| Not restricted but no coordinates | 1,566 |
| No listing date in the source | 154 |

## What is not here

- No photographs.
- No Wikipedia text.
- No email addresses or other contact details. Some place names include owners' names, as listed in the public Register.
- No street, town, coordinates, Wikidata ID or nomination link for places the National Park Service restricts.
- 203 later or extra National Register records of places already in the file are left out. A row is a National Register record, not always a separate place: about 1,000 rows are boundary increases, decreases or additional documentation for another listing, and some Wikidata IDs are shared by related records.
- 33 coordinates that did not pass our checks (outside the listed state or county, with no trusted replacement) are left blank.

## Coordinates

Most points come from National Park Service spatial data: a point, or the center of the property boundary. Every point that moved more than 5 miles was found by an audit that tested each mapped point against its listed state and county (US Census TIGER 2024 boundaries) and its distance from the listed town; most of the smaller moves came from later checks of individual places. 321 points that were off the listed place were replaced after checking against public sources. Of those, 252 moved more than a quarter mile, 199 moved more than 5 miles and 165 moved more than 25 miles (the largest is about 117 miles). The other 69 were small refinements of a quarter mile or less. Sources used: Wikidata (CC0), Wikipedia, the US Census Bureau geocoder, the Historical Marker Database, Waymarking, and National Park Service, state park and state or county agency pages. We publish only the coordinate numbers, not text or maps from those sources. Those rows say `Atlas correction` in `coordinates_source`. [coordinate_corrections.csv](coordinate_corrections.csv) lists each one with the National Park Service point, our replacement, the distance moved and the page we checked against. Check any row yourself before relying on it. Our replacements are checked against public pages, not surveyed. We did not use OpenStreetMap or Google data.

No coordinates: 356 places listed after 22 May 2026 (added from the weekly lists), 33 points that failed our checks, and the rest have no point in the National Park Service data. Three places with no National Park Service point (Wigwam Village No. 7, Edmund Pettus Bridge, Cucamonga Service Station) were given one from public pages (Wikipedia, or the Census geocoder for Wigwam Village No. 7) and also say `Atlas correction`; they are in the corrections file with no distance.

## Sources

- National Register listing data and most coordinates: National Park Service.
- Wikidata identifiers: Wikidata, CC0.

## License and credit

Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE](LICENSE). The National Register listing records come from the National Park Service, a US government source. The licence covers our compilation, corrections and checks. Please credit: "Data: Historic Places Atlas, CC BY 4.0. Built on National Register of Historic Places data from the National Park Service and Wikidata identifiers. Downloaded [date]." To cite the dataset, use [CITATION.cff](CITATION.cff).

## Accuracy and corrections

The official National Register is kept by the National Park Service, and its files are the authority. Check the official record before relying on a listing status, date or location. If you find an error, please open an issue on this repository.

## About

Maintained by [Historic Places Atlas](https://historicplacesatlas.com), an independent site. It is not affiliated with the National Park Service. The `atlas_url` column links each row to its place page there.
