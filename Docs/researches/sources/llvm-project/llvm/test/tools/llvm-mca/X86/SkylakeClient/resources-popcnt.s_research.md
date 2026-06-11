# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-popcnt.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-popcnt.s`
This is the `popcnt` counterpart to `lzcnt`, covering word/dword/qword register and memory forms. The file confirms a uniform model of 1 uOp, 3-cycle latency, 1.00 throughput on register inputs, plus the usual extra load uOp and 8-cycle latency for memory inputs. Integration role is straightforward scheduling regression coverage for a common bit-count primitive. Study note: compare directly with `resources-lzcnt.s`; the modeled numbers are identical.
