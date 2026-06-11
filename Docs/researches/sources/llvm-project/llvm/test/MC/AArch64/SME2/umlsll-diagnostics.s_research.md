# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsll-diagnostics.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsll-diagnostics.s`
- Purpose: negative assembler test for `umlsll`, the wider subtract-long family that requires both SME2 and `sme-i16i64`.
- Configuration: single `RUN:` with `not llvm-mc ... -mattr=+sme2,+sme-i16i64`; diagnostics are matched exactly.
- Important checks: rejects malformed vector lists, wrong grouped-vector counts, restricted indexed register violations, invalid selector register range, invalid slice offsets, wrong matrix suffix, and oversized lane indices.
- Dependencies/integration: covers operand matcher and diagnostic paths for the `.s`/`.d` widening subtract-long family, analogous to `umlall-diagnostics.s`.
- Risks: as with the other diagnostics files, exact wording checks are fragile; additionally, overlap with `umlall` rules means future matcher-sharing changes can break multiple files at once.
- Study notes: this file is a concise specification of operand constraints shared by widening SME2 instructions, especially the requirement that `.d` forms and certain grouped encodings live behind `+sme-i16i64` as well as `+sme2`.
