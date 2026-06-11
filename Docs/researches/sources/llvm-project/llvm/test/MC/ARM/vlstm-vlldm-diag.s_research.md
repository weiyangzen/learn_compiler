# Research: sources/llvm-project/llvm/test/MC/ARM/vlstm-vlldm-diag.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vlstm-vlldm-diag.s`
Purpose: negative tests for lazy load/store multiple register-list shape and base-register validity. Important contract is that only exactly `{d0-d15}` or `{d0-d31}` are accepted, and `pc` cannot be the base. Risk: parser must reject many almost-valid contiguous lists with clear diagnostics.
