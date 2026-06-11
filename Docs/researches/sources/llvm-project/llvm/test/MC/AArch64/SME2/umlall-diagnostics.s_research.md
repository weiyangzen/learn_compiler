# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall-diagnostics.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall-diagnostics.s`
- Purpose: negative assembler test for SME2 `umlall`, focused on operand validation and exact diagnostic text.
- Configuration: single `RUN:` uses `not llvm-mc ... -mattr=+sme2,+sme-i16i64` and checks stderr with `FileCheck`; `+sme-i16i64` is required because `umlall` reaches `.d` destinations here.
- Important checks: covers invalid vector-list widths, non-consecutive or wrongly typed list members, restricted indexed registers (`z0..z15` only in indexed forms), invalid `w` select register range (`w8..w11`), bad slice offsets, wrong matrix suffix, and lane index overflow.
- Dependencies/integration: exercises parser/operand matcher diagnostics in the AArch64 SME2 assembler, complementing the positive encoding suite.
- Risks: exact-message tests are intentionally brittle; wording changes in diagnostics can fail the test even if validation logic is still correct.
- Study notes: the file makes operand rules explicit, especially the slice syntax contract (`<immf>:<imml>` with fixed width), grouped-vector cardinality rules, and destination suffix expectations (`za.s` vs `za.d`).
