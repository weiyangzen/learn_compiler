# Research: sources/llvm-project/llvm/unittests/Target/ARM/ARMSelectionDAGTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/ARM/ARMSelectionDAGTest.cpp`
- Purpose: ARM analogue of the AArch64 DAG tests, focused here on known-bit reasoning for ARM NEON immediate OR/BIC vector operations.
- Important symbols/config: fixture builds an `armv7` `TargetMachine` with `cortex-a9` and `+neon`; tests synthesize `ARMISD::VORRIMM` and `ARMISD::VBICIMM` using encoded immediates from `ARM_AM::createVMOVModImm`.
- Dependencies/integration: touches generic `SelectionDAG` known-bits analysis plus ARM-specific immediate decoding and target opcodes.
- Risks/study notes: tests pin exact per-lane constant expansion for different `cmode` encodings; freeze coverage checks these ops remain analyzable after `FREEZE`.
