# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sumlall-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sumlall-diagnostics.s`
Purpose: negative coverage for `sumlall`.
Important symbols/configuration: checks malformed grouped lists, invalid indexed-vector register class/range, bad ZA select register and `immf:imml` select slice syntax, wrong ZA suffix, and lane bounds (`[0,15]`).
Dependencies/integration: parser-side validation for long multiply-accumulate into ZA slices, including the special slice notation like `w8, 0:3`.
Risks/study notes: the slice diagnostic is especially informative: the parser expects a structured `<immf>:<imml>` window with alignment and width-dependent bounds, which is central to understanding this instruction family.
