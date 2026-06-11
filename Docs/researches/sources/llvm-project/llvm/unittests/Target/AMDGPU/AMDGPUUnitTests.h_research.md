# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.h

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.h`
- Purpose: declares shared AMDGPU unittest helpers and base fixtures.
- Important symbols/config: exposes `createAMDGPUTargetMachine`, `AMDGPUTestBase`, and `AMDGPUCodeGenTestBase`; includes `CodeGenTestBase` and AMDGPU target/subtarget headers.
- Dependencies/integration: this header is the common entrypoint for AMDGPU target tests that need target initialization or generic codegen-test harness support.
- Risks/study notes: thin but central; fixture inheritance choice signals whether a test needs only target init or full MIR/codegen harness functionality.
