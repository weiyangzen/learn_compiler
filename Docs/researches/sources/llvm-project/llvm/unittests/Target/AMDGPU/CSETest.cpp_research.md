# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/CSETest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/CSETest.cpp`
- Purpose: verifies GlobalISel CSE distinguishes otherwise identical operations when their result attributes differ by register class or register bank.
- Important symbols/config: builds a minimal `MachineFunction`, uses `MachineIRBuilder`, `GISelCSEInfo`, and `CSEMIRBuilder`; compares `G_ADD` built as plain LLT, explicit SGPR regclass, and SGPR regbank forms.
- Dependencies/integration: depends on AMDGPU register-bank/register-class separation and GlobalISel CSE keying.
- Risks/study notes: key invariant is that CSE must not merge instructions with different vreg attribute semantics; second half ensures exact attribute matches do CSE successfully.
