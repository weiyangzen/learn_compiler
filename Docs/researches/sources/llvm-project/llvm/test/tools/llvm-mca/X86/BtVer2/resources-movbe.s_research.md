# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-movbe.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-movbe.s`
- Purpose: validates BtVer2 modeling for byte-swap move instructions in 16/32/64-bit load/store forms.
- Important configuration/symbols: same `llvm-mca`/`FileCheck` harness; assembly uses `movbe`, while checks canonicalize to `movbew/movbel/movbeq`.
- Dependencies/integration: tied to X86 asm parser canonicalization plus BtVer2 load/store scheduling. Store forms only exercise `JSAGU`; load forms use `JLAGU` and split pressure across `JALU0/JALU1`.
- Risks/study notes: very small file, so any backend renaming or scheduling tweak is immediately visible. It is useful for confirming that byte-swap is folded into a single uOp here rather than modeled as load/store plus explicit endian-conversion micro-ops.
