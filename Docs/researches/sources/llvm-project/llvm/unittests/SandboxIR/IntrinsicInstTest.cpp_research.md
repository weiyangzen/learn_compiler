# Research: sources/llvm-project/llvm/unittests/SandboxIR/IntrinsicInstTest.cpp

Source group: `group-007254-fd9ac9574372`
Grouped report: `Docs/researches/groups/group-007254-fd9ac9574372_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/IntrinsicInstTest.cpp`
- Purpose: verifies SandboxIR intrinsic-instruction wrappers mirror underlying LLVM intrinsic instruction behavior.
- Important symbols/config: fixture parses IR with several intrinsics (`llvm.sideeffect`, `llvm.assume`, `llvm.uadd.sat.i8`, `llvm.smax.i8`); test compares `sandboxir::IntrinsicInst` against `llvm::IntrinsicInst` for `classof`, intrinsic ID, associativity/commutativity, assume-like classification, and `mayLowerToFunctionCall`.
- Integration role, risks, study notes: this is an adapter-consistency test for SandboxIR’s wrapped instruction model. Any divergence between SandboxIR forwarding logic and LLVM core APIs should show up here first.
