# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrHTM.td

Source group: `group-006549-676fceaee042`
Grouped report: `Docs/researches/groups/group-006549-676fceaee042_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrHTM.td`
Purpose: defines PowerPC Hardware Transactional Memory instructions, builtins/intrinsic lowering, pseudos requiring custom insertion, and a few user-facing aliases.

Important symbols/configuration:
- `HTM_get_imm` is an `SDNodeXForm` helper that converts immediate SDNodes to `i32` immediates for instruction operands.
- `TCHECK_RET` and `TBEGIN_RET` are `PPCCustomInserterPseudo`s with `hasSideEffects = 1`; they indicate custom lowering rather than direct encodings.
- Real HTM instructions live under `let Predicates = [HasHTM]`: `TBEGIN`, `TEND`, `TABORT*`, `TSR`, `TRECLAIM`, `TRECHKPT`, `TCHECK`.
- Most transactional ops define `Defs = [CR0]` or use record-form classes because architecturally they report pre-instruction transaction state via CR0.
- Builtin patterns lower `int_ppc_*` intrinsics to instructions, SPR accesses (`MFSPR8`/`MTSPR8` for `TEXASR`, `TFHAR`, `TFIAR`), and extended mnemonics.

Dependencies/integration:
- Reuses HTM-specific encoding classes from `PPCInstrFormats.td`: `XForm_htm0/1/2/3`, plus generic `XForm_base_r3xo`.
- Uses `PPCCustomInserterPseudo`, so some semantics are implemented later in custom inserter code, not visible here.
- SelectionDAG patterns include a notable semantic adjustment: `int_ppc_tbegin` becomes `XORI (TBEGIN_RET ...), 1` to invert the EQ bit and match builtin return-value conventions.
- `int_ppc_ttest` is lowered through `TABORTWCI 0, (LI 0), 0` wrapped in `INSERT_SUBREG`, showing an intentionally indirect encoding choice.

Risks:
- CR0 semantics are subtle: almost all HTM instructions expose old transaction-state bits, and `tbegin.` additionally uses EQ for success/failure; lowering must preserve that exact contract.
- The pseudo/custom-inserter boundary means behavior cannot be fully understood from this file alone; `TBEGIN_RET` and `TCHECK_RET` are placeholders for later expansion.
- Some operands are immediates encoded in GPR fields (`TABORTWCI`, `TABORTDCI` use `u5imm:$RB`), so mnemonic similarity hides operand-kind differences.
- The `ttest` lowering is non-obvious and could surprise anyone expecting a dedicated instruction pattern.

Study notes:
- Read the comment block before the builtin patterns; it explains the CR0 and `tbegin` API mismatch, which is the key semantic detail in this file.
- Group the instructions by behavior: begin/end/suspend/resume, abort variants, reclaim/checkpoint/check.
- The alias section (`tend.`, `tendall.`, `tsuspend.`, `tresume.`) shows which encodings are treated as canonical extended mnemonics.
