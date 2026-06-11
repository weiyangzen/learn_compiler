# Research: sources/llvm-project/llvm/unittests/SandboxIR/CMakeLists.txt

Source group: `group-007254-fd9ac9574372`
Grouped report: `Docs/researches/groups/group-007254-fd9ac9574372_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/CMakeLists.txt`
- Purpose: build manifest for `SandboxIRTests`.
- Important symbols/config: links `AsmParser`, `SandboxIR`, `Core`, `Analysis`; registers test sources including `IntrinsicInstTest.cpp`, `PassTest.cpp`, `RegionTest.cpp`, `OperatorTest.cpp`, and others not shown here.
- Integration role, risks, study notes: shows SandboxIR tests depend on both IR parsing and analysis infrastructure. If new SandboxIR APIs need coverage, this is the target to extend.
