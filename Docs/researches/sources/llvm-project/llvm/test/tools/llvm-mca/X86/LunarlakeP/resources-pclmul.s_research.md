# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-pclmul.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-pclmul.s`
- Purpose: tests Lunarlake scheduling for legacy `pclmulqdq` register and memory forms.
- Important config/symbols: only two instructions, both with immediate `$11`; register form is 1 uOp/3-cycle latency, memory form adds a load uOp and reaches 10-cycle latency.
- Dependencies: `llvm-mca` instruction-table output and the Lunarlake port-resource model.
- Integration role: narrow guardrail for carry-less multiply modeling outside the AVX/VEX form covered elsewhere.
- Risks: tiny test means any encoding-specific regression outside this exact immediate/form will not be caught.
- Study notes: execution is on vector ports 02/03 for the compute part; memory form adds standard load-port pressure on 20/21/22.
