# LIFELIKE (SAOS) Authors Atlas

**Open the atlas: https://atlas-science.github.io/LIFELIKE_atlas/**

A map of the people of **LIFELIKE (SAOS), the Workshop on Lifelike Computing Systems**: a workshop on computers with some features of living beings: they learn, adapt and organize themselves. Until 2019 it was called SAOS, the Workshop on Self-Optimisation in Autonomic and Organic Computing Systems.

- Every circle is a person who took part in LIFELIKE (SAOS).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at LIFELIKE (SAOS).
Type a name or a word of a title in the search box.

## Where it meets

LIFELIKE (SAOS) has its own organizers. As SAOS it met with ARCS from 2013 to 2019; as LIFELIKE it meets with ALIFE, the conference on artificial life.

| Host | Conference | Years in this atlas |
|---|---|---|
| ARCS | International Conference on Architecture of Computing Systems | 2013, 2014, 2015, 2016, 2017, 2018, 2019 |
| ALIFE | Conference on Artificial Life | 2020, 2021, 2022 |

## Where the data come from

- The papers come from dblp (https://dblp.org/db/conf/arcs/, https://dblp.org/db/conf/lifelike/) and the lists of the publisher (VDE Verlag) and the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the organizers of most SAOS years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
