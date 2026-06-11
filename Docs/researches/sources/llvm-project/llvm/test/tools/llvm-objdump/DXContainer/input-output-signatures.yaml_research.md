# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/DXContainer/input-output-signatures.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/DXContainer/input-output-signatures.yaml`
- Purpose: DXContainer fixture validating objdump printing of input/output/patch-constant signatures and dynamic table-width formatting. It uses deliberately large indexes, registers, long names, and verbose system-value enums to force column widening.
- Dependencies/integration/risk/study notes: Important parts are `ISG1`, `OSG1`, and `PSG1` signature `Parameters`. This is a formatting-heavy test, but it also documents the semantic mapping from masks/system values/min precision to printed signature tables.
