# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-movbe.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-movbe.s`
- Purpose: verifies Lunarlake modeling for endian-swapping `movbe` word/dword/qword load and store forms.
- Important config/symbols: all six cases are explicitly size-qualified in checks (`movbew`, `movbel`, `movbeq`); stores are `MayStore`, loads are `MayLoad`.
- Dependencies: same `llvm-mca`/`FileCheck` harness and Lunarlake port table as other files in this directory.
- Integration role: isolates `movbe` from generic load/store tests, which is useful because byte-swap semantics can map differently than ordinary moves.
- Risks: load latencies are modeled at `100`, suggesting special/placeholder handling; if backend semantics improve, this file will churn immediately.
- Study notes: stores use 3-4 uOps with store-data/store-address pressure; loads concentrate on load ports 20/21/22 and have much worse throughput than stores.
