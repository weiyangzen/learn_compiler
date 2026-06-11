# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-overload-dependent-type-validation.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-overload-dependent-type-validation.td`
Negative validation suite for dependent intrinsic types. `LLVMMatchType`, `LLVMScalarOrSameVectorWidth`, and `LLVMVectorOfAnyPointersToElt` intentionally reference non-`llvm_any*` overload slots or out-of-range slots across `TEST0`..`TEST4`, and tblgen must reject each. It guards intrinsic type-schema correctness.
