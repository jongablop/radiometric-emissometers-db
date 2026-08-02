# Radiometric Emissometers DB

A structured, citable dataset of published radiometric emissometer instrument designs,
extracted and normalized from the scientific literature: bibliographic metadata,
instrument specifications, author affiliations, and citation relationships.

This repository holds **data only** — no processing code, no site code. It is built and
populated by a separate private pipeline repository, and consumed by a separate public
site repository at a pinned tagged release (see `.zenodo.json` / `CITATION.cff` for how
to cite a given version).

## Contents

```
data/
├── papers/               one JSON record per paper, see schema below
│   └── <id>.json
├── graph.json             citation graph (D3/force-graph node-link format)
├── index.csv               flattened one-row-per-paper view
└── datapackage.json        Frictionless Data Package descriptor for index.csv
```

## Record identifiers

Each paper's `id` is its DOI. Of the 7 papers in the corpus with no DOI, 2 have a Scopus
id and use a `scopus_<scopus_id>` fallback identifier; the remaining 5 (pre-1970 papers
not in Scopus) use `noid-<bibtex-key>`, reusing the citation key already assigned to them
in the source bibliography. No-DOI papers still appear in `data/papers/` and
`data/index.csv`, but as isolated nodes in `data/graph.json` — they carry no
`cites`/`cited_by` edges.

## `data/papers/<id>.json` schema

```json
{
  "id": "10.1063/1.2393157",

  "bibliographic": {
    "doi": "10.1063/1.2393157",
    "scopus_id": "33751577360",
    "title": "New experimental device for infrared spectral directional emissivity measurements in a controlled environment",
    "authors": ["..."],
    "year": 2006,
    "venue": "Review of Scientific Instruments"
  },

  "location": {
    "corresponding_country": "FR",
    "affiliations": [
      { "name": "CNRS", "country": "FR", "city": "...", "author_position": "first" }
    ]
  },

  "instrument": {
    "detection_method": ["FTIR"],
    "spectral_range_um": [2, 12],
    "direction": "directional",
    "temperature_measurement_method": ["thermocouple"],
    "temperature_control_method": ["furnace"],
    "temperature_range_K": [300, 1500]
  },

  "citations": {
    "total": 177,
    "total_updated": "2026-08-01",
    "cites": ["10.xxxx/other-corpus-paper"],
    "cited_by": ["10.xxxx/another-corpus-paper"]
  },

  "meta": {
    "created": "2026-08-01",
    "updated": "2026-08-01",
    "changelog": [
      { "date": "2026-08-01", "change": "initial import from all-corrected.csv" }
    ]
  }
}
```

Field notes:

- **`location.corresponding_country`** is the single value the map defaults to — pulled
  from Scopus's `correspondence` field, falling back to the first author's country on the
  rare paper where Scopus doesn't populate it. `location.affiliations` keeps the full
  author/affiliation list so no information is lost.
- **`instrument`** only carries the fields that are in scope: detection method, spectral
  range, direction, temperature measurement/control method, temperature range. Fields such
  as `semitransparent`, `materials`, `domain`, `vacuum`, `integration_software`,
  `directional_method`, and `lock_in_amplifier` are intentionally not part of the public
  schema.
- **`citations.total_updated`** records when `citations.total` was last pulled from
  Scopus, separate from `meta.updated` (which tracks edits to the record itself) — citation
  counts go stale, this makes that visible.
- **`citations.cites`** is ground truth from the pipeline's citation database;
  **`citations.cited_by`** is derived from it, and both are regenerated together.
- There is no `citations.by_year` field and no `meta.status` field — both are out of scope
  for this dataset.
- **`meta.changelog`** is append-only — edits to a record add an entry rather than
  overwriting history.
- **`instrument.direction`** is one of `directional` (angle-scanning), `normal` (single
  angle at 0°), or `hemispherical` (integrated over the hemisphere) — the source data
  distinguishes normal-incidence from angle-scanning measurements, so the schema keeps
  both rather than collapsing them into one "directional" bucket.

### Known data quality notes (from `clean.py`'s import)

- The source spreadsheet doesn't cleanly separate a detection/heating *method* from its
  brand/model (e.g. `"FTIR, Bruker Vertex 70v"`), so `detection_method`,
  `temperature_measurement_method`, and `temperature_control_method` sometimes include a
  brand/model string as a separate list entry rather than only the method name.
- Values the original curator marked uncertain (trailing `?`/`??`/`???`) had the `?`
  stripped and were imported as-is; fully unparseable/uncertain values were dropped.
  `spectral_range_um` entries recorded as `"total"` (a total-hemispherical, not spectral,
  measurement) were dropped rather than guessed at.
  See `radiometric-emissometers-pipeline/clean_report.txt` for the full list of rows this
  affected.
- **Known duplicate**: `noid-maki1960emissivity` and
  `noid-maki1960normalspectralemissivityinfrared` appear to be the same 1960 Maki/Stair/
  Johnston paper entered twice in the source spreadsheet with slightly different
  hand-corrected instrument values — not yet resolved, needs a manual decision on which
  (if not both) to keep.

## `data/graph.json`

Standard D3/force-graph node-link shape:

```json
{
  "nodes": [
    { "id": "10.1063/1.2393157", "title": "...", "year": 2006, "citation_count": 177 }
  ],
  "links": [
    { "source": "10.1063/1.2393157", "target": "10.xxxx/...", "type": "cites" }
  ]
}
```

No-DOI papers appear as nodes with no incident links (see "Record identifiers" above).

## `data/index.csv` + `data/datapackage.json`

`index.csv` is a flattened, one-row-per-paper view of the same data (array fields joined
with `;`) for spreadsheet browsing and Zenodo's file preview. `datapackage.json` is the
Frictionless Data Package descriptor for it — the source of truth for column types/enums
that both the CSV and the per-paper JSON schema validate against.

## License

Data is released under [CC-BY-4.0](LICENSE). Please cite this dataset using the metadata
in `CITATION.cff` / `.zenodo.json`.
