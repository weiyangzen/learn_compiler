# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-errors.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-errors.s`
- Purpose: negative test suite for PPC64 assembler diagnostics.
- Important symbols/config: runs `not llvm-mc` for both endian triples and checks emitted errors with `FileCheck`; expected failures cover invalid operands, invalid register numbers/names, out-of-range immediates, bad TLS usage, illegal memory forms, and prefixed ISA 3.1 operand constraints.
- Dependencies/integration: depends on precise diagnostic text from the MC parser and operand validators, not just failure/no-failure behavior.
- Integration role: complements encoding tests by locking down rejection paths and user-facing error quality for malformed PowerPC assembly.
- Risks: diagnostic-string tests are intentionally brittle; any wording changes in the assembler will require updates. The file also mixes many unrelated failure classes, so one parser behavior change can trigger multiple diffs.
- Study notes: this file documents operand rules well: signed vs unsigned 16-bit limits, DS-form alignment restrictions for `ld`, register number range checks, and which instructions require or forbid memory operands.
