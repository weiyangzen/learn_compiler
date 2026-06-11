# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-1.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-1.yaml`
- Purpose: mixed TPI/IPI merge fixture where ID records reference real type records across all major reference forms.
- Important symbols/config: TPI defines `LF_POINTER`, `LF_FIELDLIST`, `LF_ARGLIST`, `LF_STRUCTURE FooBar`, `LF_MFUNCTION`, and `LF_PROCEDURE`; IPI defines `LF_FUNC_ID main`, `LF_MFUNC_ID FooMethod`, and `LF_UDT_MOD_SRC_LINE` pointing at `FooBar`.
- Dependencies/integration: exercises cross-stream remapping from IPI IDs into merged TPI indices.
- Risks/study notes: comments state the three IPI record kinds that reference TPI (`LF_FUNC_ID`, `LF_UDT_MOD_SRC_LINE`, `LF_MFUNC_ID`); unintuitive but valid topological order is deliberate.
