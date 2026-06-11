# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-movbe.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-movbe.s`
Purpose: regression for byte-swap load/store move instructions. Important coverage: `movbe` word/dword/qword loads and stores; loads are 2 uOps/6-cycle/0.50 throughput, while stores are 3 uOps/2-cycle/0.50 throughput and hit multiple store resources. Dependencies/integration: validates that endian-swapping moves are not mistaken for plain loads/stores. Risks/study notes: the cost asymmetry between load and store forms is the main study point; store forms are decomposed enough that scheduler simplifications would show up clearly.
