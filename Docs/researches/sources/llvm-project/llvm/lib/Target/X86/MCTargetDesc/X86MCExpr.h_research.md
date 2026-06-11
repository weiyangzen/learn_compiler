# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCExpr.h

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCExpr.h`
Purpose: X86-specific `MCTargetExpr` representing a register as an expression, mainly for extended variable assignments / inline `.set`-like contexts.

Important symbols/configuration:
- `X86MCExpr` stores `MCRegister Reg`.
- `create`, `getReg`, `printImpl`, `inlineAssignedExpr`, `isEqualTo`.
- `printImpl` emits `%` for AT&T or no prefix for Intel based on `MCAsmInfo::getAssemblerDialect()`.

Dependencies:
- `X86ATTInstPrinter` for register names, MC expression/context/streamer classes.

Integration role:
- Lets the MC layer carry a register-valued target expression with X86-aware printing behavior.

Risks:
- `classof` treats any `MCExpr::Target` as potentially `X86MCExpr`; safe only in X86 contexts.
- `evaluateAsRelocatableImpl` always returns false, so it cannot participate in ordinary relocatable arithmetic.

Study notes:
- This is intentionally tiny: it is more about syntax-preserving expression transport than evaluation.
