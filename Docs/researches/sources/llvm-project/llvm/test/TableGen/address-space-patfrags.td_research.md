# Research: sources/llvm-project/llvm/test/TableGen/address-space-patfrags.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/address-space-patfrags.td`
DAG-isel and GlobalISel test for memory-pattern fragments with address-space/alignment constraints. `pat_frag_a`, `pat_frag_b`, `truncstorei16_addrspace`, and related `Pat` rules verify generated matcher predicates for load/store address spaces, alignment checks, and truncstore size semantics; dependency is `llvm/Target/Target.td`. It protects memory-operand matching logic across both selector backends.
