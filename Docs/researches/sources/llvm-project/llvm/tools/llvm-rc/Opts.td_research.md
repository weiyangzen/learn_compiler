# Research: sources/llvm-project/llvm/tools/llvm-rc/Opts.td

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/Opts.td`
- Purpose: declarative option schema for `llvm-rc`.
- Important symbols: helper classes `S`, `JS`, `F` plus undocumented variants define Windows-style `/` or `-` prefixed options. User-facing defs include `fileout`, `define`, `undef`, `lang_id`, `lang_name`, `includepath`, `noinclude`, `add_null`, `dupid_nowarn`, `verbose`, `help`, `codepage`, `dry_run`, `no_preprocess`, and hidden `###`.
- Compatibility behavior: many unsupported-but-accepted switches (`NOLOGO`, `R`, `SL`, `W`, `FM`, `Q`, `G`, `GN`, `G1`, `G2`) are parsed only to preserve compatibility with Microsoft `rc.exe`.
- Dependencies: includes LLVM option TableGen definitions from `llvm/Option/OptParser.td`.
- Integration role: feeds the option parser codegen consumed by `llvm-rc`.
- Risks: semantic support is not guaranteed by presence in this file; some options are parse-only placeholders.
- Study notes: the `/` vs `-` dual-prefix behavior is encoded directly in the option classes, which is important for Windows tool compatibility.
