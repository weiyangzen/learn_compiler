# Research: sources/llvm-project/llvm/test/MC/AArch64/basic-a64-diagnostics.s

Source group: `group-006750-4ab7a5fe3e18`
Grouped report: `Docs/researches/groups/group-006750-4ab7a5fe3e18_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/basic-a64-diagnostics.s`
This is a negative MC test for the AArch64 assembler parser. The `RUN:` lines drive `llvm-mc -triple aarch64-none-linux-gnu` expecting failure, then validate stderr with `FileCheck`. Its purpose is not encoding correctness, but diagnostic quality: wrong operand classes, bad immediates, illegal aliases, invalid relocations, forbidden register forms (`sp`/`wsp`/`xzr`/`wzr`), and out-of-range branch/load/store offsets.

Important visible test structure:
- `CHECK-ERROR` is the common prefix; architecture-specific variants appear as `CHECK-ERROR-ARM64` and also many `CHECK-ERROR-AARCH64` lines.
- The file is organized by instruction family: add/sub, logical, bitfield, compare/branch, FP ops, load/store forms, move-wide immediates, PC-relative addressing, system instructions, and branch/register instructions.
- It exercises both canonical mnemonics and aliases (`mov`, `cmp`, `cmn`, `neg`, `negs`, `cset`, `cinc`, `cneg`, etc.), which is important because alias matching can change which diagnostic is emitted.
- Placeholder symbols and relocations (`lbl`, `loc`, `variable`, `:lo12:`, `#:abs_g0:` and related forms) specifically test relocation parsing and symbol-expression validation.
- Some checks use line-relative assertions like `[[#@LINE-1]]`, so section edits can invalidate diagnostics if line counts move.

Dependencies and integration role:
- Depends on LLVM’s MC test harness conventions: `llvm-mc`, `%t` temp files, and `FileCheck`.
- Integrates with AArch64 asm parser/operand matcher behavior rather than codegen; failures here usually mean parser diagnostics, alias precedence, or operand constraint logic changed.
- The breadth of coverage makes it a regression net for error wording and caret placement across many parser entry points.

Risks and maintenance notes:
- Visible prefix inconsistency is the biggest risk: the `RUN:` line enables `CHECK-ERROR-ARM64`, but the file also contains many `CHECK-ERROR-AARCH64` directives. If that is literal, those checks are easy to miss or silently drift.
- The file is highly brittle by design: exact message text, caret column, and alias-selection behavior are asserted. Small parser refactors can require mass updates.
- Comments already note one alias-priority issue around `orn`; that suggests diagnostic selection is intentionally sensitive and may regress when matcher tables change.
- Because coverage is monolithic, a parser wording change in one subsystem can make this file noisy and harder to review than smaller focused tests.

Study notes:
- Read it as a catalog of AArch64 operand rules: shift ranges, register-class compatibility, legal `sp`/`zr` usage, relocation contexts, and scaled/unscaled addressing constraints.
- The load/store sections are especially useful for learning encoded offset rules, because they distinguish range, alignment, addressing mode, and base-register legality.
- The system-instruction block is a compact reference for readable vs writable sysregs and register-required vs register-forbidden `ic`/`tlbi` forms.
- If researching parser behavior, group failures by section heading first; each section maps cleanly to one operand parser family.
