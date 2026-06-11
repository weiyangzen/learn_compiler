# Research: sources/mold/lib/tar.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/tar.cc`
- Purpose: creates tar archives with PAX path headers, used for mold’s reproducibility bundle output.
- Important symbols: `UstarHeader`, `finalize`, `encode_path`, `TarWriter::open`, `append`, destructor.
- Dependencies/integration: uses `path_clean` and `align_to` from shared utilities; Windows maps `ftruncate` to `_chsize_s`.
- Risks/study notes: always emits a PAX header even for short names; `append` rewrites trailing two zero blocks by truncating/expanding the file after each append, which is simple but not streaming-optimal.
