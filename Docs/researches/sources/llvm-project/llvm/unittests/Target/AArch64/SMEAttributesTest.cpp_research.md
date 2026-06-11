# Research: sources/llvm-project/llvm/unittests/Target/AArch64/SMEAttributesTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/SMEAttributesTest.cpp`
- Purpose: verifies parsing and semantic interpretation of AArch64 SME-related function attributes and call-transition requirements.
- Important symbols/config: aliases `SA = SMEAttrs`, `CA = SMECallAttrs`; `parseIR` builds tiny modules from inline IR; tests cover `PSTATE.SM` interface/body flags plus ZA and ZT0 sharing/new/preserved states, debug-death validation of illegal combinations, and call-transition queries like `requiresSMChange`, `requiresPreservingZT0`, `requiresLazySave`.
- Dependencies/integration: uses IR parser and attribute strings such as `"aarch64_pstate_sm_enabled"`, `"aarch64_in_za"`, `"aarch64_new_zt0"`.
- Risks/study notes: this file is a strong behavioral spec for frontend/backend agreement on SME function attributes; transition logic is policy-heavy and easy to break when adding new state combinations.
