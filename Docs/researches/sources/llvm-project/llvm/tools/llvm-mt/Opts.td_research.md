# Research: sources/llvm-project/llvm/tools/llvm-mt/Opts.td

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mt/Opts.td`
- Purpose: declarative CLI for `llvm-mt`, mirroring many `mt.exe` spellings.
- Important symbols/config: supported options include `/manifest`, `/out:`, `/notify_update`, and help aliases; many others are grouped as `unsupported` and intentionally accepted only to warn/ignore.
- Dependencies: `llvm/Option/OptParser.td`; consumed by generated `Opts.inc`.
- Integration role: enables mt.exe-like slash-prefixed parsing with joined and separate forms.
- Risks: several “unsupported” options still appear in the parser and may create a false sense of compatibility; `canonicalize`, `check_for_duplicates`, and similar names are accepted but nonfunctional.
- Study notes: `manifest` is `Separate`, so multiple `/manifest file` pairs are expected rather than a comma list.
