# Research: sources/llvm-project/llvm/tools/llvm-objdump/OtoolOpts.td

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/OtoolOpts.td`
- Purpose: TableGen option spec for the `llvm-otool` compatibility frontend.
- Important configuration: short Mach-O-centric flags like `-a`, `-arch`, `-C`, `-d`, `-D`, `-G`, `-h`, `-I`, `-l`, `-L`, `-o`, `-p`, `-P`, `-r`, `-s`, `-t`, `-v`, `-V`, `-x`, `-X`, plus `-chained_fixups` and `-dyld_info`.
- Special handling: obsolete/unsupported flags are grouped under `grp_obsolete` with hidden help text; `llvm-objdump.cpp` emits warnings when those are seen.
- Dependencies: `llvm/Option/OptParser.td`; generates `OtoolOpts.inc`.
- Integration role: paired with `parseOtoolOptions` in `llvm-objdump.cpp`, where these terse flags are translated into the shared Mach-O globals defined via `MachODump.h`.
- Risks: many classic `otool` behaviors are explicitly not implemented; compatibility is partial and policy-heavy in the parser.
- Study notes: this file is syntax-only; the semantic mapping to objdump internals is centralized in `parseOtoolOptions`.
