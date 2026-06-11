# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/longname-truncation.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/longname-truncation.yaml`
- Purpose: synthetic PDB type input stressing very long `LF_STRUCTURE` names and unique names, likely for truncation/serialization limits in TPI handling.
- Important symbols/config: first record sets `Options: [None, HasUniqueName]` with enormous `Name` and `UniqueName`; second record is another long-name `LF_STRUCTURE` without `HasUniqueName`, with `UniqueName: ''` and `Size: 8`.
- Dependencies/integration: CodeView TPI schema consumed by LLVM PDB/yaml2pdb-style tests; exercises record encoding rather than language semantics.
- Risks/study notes: boundary behavior depends on name-length caps and distinct handling of display name vs unique name; empty `UniqueName` on a record without `HasUniqueName` is intentional and worth comparing against the flagged case.
