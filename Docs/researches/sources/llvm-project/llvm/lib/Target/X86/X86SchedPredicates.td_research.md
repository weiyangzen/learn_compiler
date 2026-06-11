# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedPredicates.td

Source group: `group-006630-8219e914b187`
Grouped report: `Docs/researches/groups/group-006630-8219e914b187_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedPredicates.td`
Defines reusable X86 scheduling predicates that let backend models select alternate scheduling behavior for special instruction forms.

Important symbols/configuration:
- `ZeroIdiomPredicate`: checks same-register operands and is the base dependency-breaking predicate for zeroing idioms.
- `ZeroIdiomVPERMPredicate`: extends zero-idiom detection with an immediate-mask check (`0x88`) for certain `VPERM` forms.
- `IsThreeOperandsLEAPredicate`: recognizes LEAs that genuinely use base, index, and nonzero/global offset.
- `LEACases`, `IsThreeOperandsLEABody`, `IsThreeOperandsLEAFn`: generate a `TII` predicate method (`isThreeOperandsLEA`) from TableGen.
- `IsCMOVArr_Or_CMOVBErr` / `IsCMOVArm_Or_CMOVBErm` and `IsSETAr_Or_SETBEr` / `IsSETAm_Or_SETBEm`: detect condition-code variants that cost extra uops on some Intel CPUs.
- `CheckLockPrefix` plus the compare-and-swap opcode sets build composite predicates for locked/atomic CAS forms, including 8-byte and 16-byte special cases.

Dependencies:
- Uses generic predicate combinators such as `CheckAll`, `CheckAny`, `CheckOpcode`, `CheckImmOperand`, `CheckFunctionPredicate`, `MCOpcodeSwitchStatement`, and `TIIPredicate`.
- Depends on X86 opcode constants and helper functions like `X86_MC::hasLockPrefix` and `X86InstrInfo::hasLockPrefix`.

Integration role:
- This file is a shared predicate library consumed by per-microarchitecture scheduling files to build `SchedWriteVariant` decisions.
- It separates instruction-shape detection from machine-specific latency/uop tables, keeping scheduling models cleaner and reusable.

Risks:
- Predicates are operand-index sensitive; backend opcode form changes can silently invalidate them.
- `ZeroIdiomPredicate` only checks operand equality, not opcode semantics, so correctness depends on each model applying it only to instructions that are true zero idioms on that CPU.
- `IsThreeOperandsLEAPredicate` uses a non-portable global check hook, which is explicit but backend-specific.

Study notes:
- This file is the bridge between machine-independent instruction classification and machine-specific schedule variants.
- When a model uses `SchedWriteVariant`, check here first to understand the predicate semantics before trusting the selected latency/uop path.
