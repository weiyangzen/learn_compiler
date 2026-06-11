# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/patfrag-errors.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/patfrag-errors.td`
Purpose: negative tests for `GICombinePatFrag`. It covers permutation explosion, unbound inputs, invalid/out-of-root outputs, nested patfrags, duplicate parameters, inconsistent definitions across alternatives, bad immediate/machine-operand arguments, MIFlags misuse, and unsupported apply/root uses. Role: hardens patfrag parsing, typing, reachability, and API contracts. Risk/study note: this file defines the edge conditions for reusable combiner fragments.
