# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.h`
Publishes generated XCore register, instruction, and subtarget enum declarations via `XCoreGen*.inc`.

Important macros are `GET_REGINFO_ENUM`, `GET_INSTRINFO_ENUM`, `GET_INSTRINFO_MC_HELPER_DECLS`, and `GET_SUBTARGETINFO_ENUM`. Integration role: common include point for symbolic instruction/register IDs across the backend and MC layers.

Study note: this header is generated-metadata plumbing rather than logic, but it is foundational because almost every XCore source depends on these enums.
