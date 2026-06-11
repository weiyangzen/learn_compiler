# Research: sources/pkg-config/glib/glib/gmirroringtable.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmirroringtable.h`
- Generated Unicode bidi-mirroring lookup table, mapping code points to mirror deltas and mirrored code points.
- Important symbols: compressed tables `MirLev0`..`MirLev3`, `GLIB_GET_MIRRORING_DELTA(x)`, and `GLIB_GET_MIRRORING(x)`.
- Dependencies are purely compile-time integer types/macros; there is no function code here. The header documents generator provenance and table packing characteristics.
- Integration role: this is binary-tooling/data infrastructure for Unicode text handling elsewhere in GLib. The macro performs a four-level indexed lookup for BMP code points and returns zero delta for `>= 0x10000`.
- Risks: generated data is opaque and hard to audit manually; correctness depends entirely on the generator pipeline and Unicode source data. Non-BMP code points are explicitly unsupported by the visible macro path.
- Study notes: the table is aggressively deduplicated, with named offsets like `MirLev3_22A8`; understanding usage is mostly about the access macro rather than the raw arrays.
