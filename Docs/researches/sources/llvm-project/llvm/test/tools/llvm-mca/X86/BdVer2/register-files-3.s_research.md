# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-3.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-3.s`
Purpose: integer PRF pressure test using two iterations of long-latency `idivl %eax` with reduced register-file size. Important checks are the 38.1% RAT stalls, 6 created integer mappings, max 3 live mappings, and 25-cycle divider pressure. Integration role is long-latency integer PRF coverage; study note: even low live-mapping counts can stall dispatch when retirement is slow.
