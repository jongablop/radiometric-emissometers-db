# Changelog

## 2.0.0 — 2026-11-30 (prepared; not released)

The instrument fields read against the papers, the instrument made an object of its own, and the layers nobody had
coded. Every v1 key is kept; a v1 reader still opens every record.

- **Repairs.** 270 instrument fields on 114 records were repaired from the text of the papers:
  corrections where the text contradicts the v1 value, completions where it names more (`data/repairs.json`, each
  with the v1 value, the v2 value, the verdict and the page; every record's `evidence` and `meta.changelog` say the
  same). 4 location and record defects were corrected or flagged.
- **Instruments.** 117 instrument files (`data/instruments/`), 16 of them
  gathering several papers, each with its records and their roles, the lineage state (confirmed by the papers or
  probable on matching hardware), the hardware block and fifteen coded variables (integration, control, software,
  data, uncertainty budget and stated uncertainty, references, check material, background, atmosphere, sample, lab
  type, comparisons, measurement type, heating class), each with its page. Every record carries `instrument_key`.
- **Coding.** 137 of the 139 papers were read in full and coded; two papers had no text available.
  The first pass is assisted and declared as such (`coding.coder`); a second human reader's verification is pending
  (`coding.verified_by` is null).
- **Scope.** Every record carries a scope: 120 in scope, 14 marginal, 5 out
  of scope (flame emissivity), with the reason. No record was removed.
- **Duplicate.** `noid-maki1960normalspectralemissivityinfrared` is flagged `duplicate_of` `noid-maki1960emissivity`
  (the same paper entered twice); it is kept so that ids stay stable.
- **Citation graph.** Rebuilt from the citing papers' own reference lists (605 links, `data/graph.json`;
  each link says how it was matched: DOI, title, first author with year and venue, or a reader; a held-out reading
  put the title matches at 19 of 20 and the author matches at 21 of 24 right, so about one link in seventeen may be
  wrong, mostly a same-author paper of the same year);
  v1's graph is kept as `data/graph_v1.json` (247 of its 438 links ran from the cited to the citing paper).
- **Vocabularies and places as data.** `data/vocab/families.json` maps every raw word of the free-text fields to a
  family; `data/vocab/codebook.json` holds the closed lists; `data/places.json` the geocoded cities.
- **Schemas.** `data/schema/*.schema.json` (JSON Schema 2020-12) for records, instruments and repairs; the
  datapackage declares version 2.0.0 and the counts.
- **File names.** Record files are named from the id with «/» and the characters Windows forbids replaced by «_»
  (five ids carry «:», e.g. `10.1023_A_1012817726103.json`); v1's names could not be checked out on Windows. The id
  inside every file is unchanged; readers should take the id from the file, not from its name.
- **Passages.** The verbatim passages behind the values are quotations from copyrighted papers and are not part of
  this CC-BY package; the page numbers are.

## 1.0.0 — 2026-08

First release: 139 records, Zenodo 10.5281/zenodo.21762418.
