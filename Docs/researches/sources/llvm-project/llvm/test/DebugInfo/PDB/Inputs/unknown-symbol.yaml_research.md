# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/unknown-symbol.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/unknown-symbol.yaml`
- Purpose: DBI symbol-stream fixture for unknown or reserved symbol kind handling.
- Important symbols/config: one `S_RESERVED1` record encoded as `UnknownSym` with raw `Data: 123456789ABCDEF0`.
- Dependencies/integration: exercises fallback decoding/printing for unsupported symbol kinds.
- Risks/study notes: raw payload preservation matters; tests likely ensure tools do not crash or misparse reserved record kinds.
