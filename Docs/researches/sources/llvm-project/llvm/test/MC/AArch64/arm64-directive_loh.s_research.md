# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-directive_loh.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-directive_loh.s`
- Purpose: tests Mach-O `.loh` directive parsing, accepted LOH kinds, alternative numeric syntax, and rejection on non-Darwin targets.
- Important symbols/configuration: labels `L1`..`L4`, global `_fct1`; known LOH kinds like `AdrpAdrp`, `AdrpLdr`, `AdrpAddLdr`, etc.; `UNKNOWN` checks expect “unknown directive” on ELF/Windows triples.
- Dependencies/integration role: exercises assembler-directive parsing for linker optimization hints and target-specific directive availability.
- Risks: no object-level validation of emitted LOH payloads, only textual acceptance/echo and parser errors.
- Study notes: useful map of LOH mnemonic-to-numeric IDs and argument counts.
