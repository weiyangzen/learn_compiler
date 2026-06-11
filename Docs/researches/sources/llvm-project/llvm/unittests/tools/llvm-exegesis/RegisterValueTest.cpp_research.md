# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/RegisterValueTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/RegisterValueTest.cpp`
- Verifies `bitcastFloatValue` mappings for predefined floating-point constants across half, single, and double semantics.
- Important enum/values: `PredefinedValues::{POS_ZERO, NEG_ZERO, ONE, TWO, INF, QNAN, LARGEST, SMALLEST_NORM, SMALLEST, ULP, ONE_PLUS_ULP}`.
- Integration role: canonical bit-pattern contract for register initialization helpers; low risk but ABI-sensitive for floating representations.
