# Research: sources/rust/compiler/rustc_mir_transform/src/instsimplify.rs

## Purpose
`instsimplify.rs` implements peephole MIR optimizations. It runs in two named modes, before inlining and after simplify-CFG, and rewrites simple instruction patterns into cheaper or more canonical MIR when `mir_opt_level > 0`.

## Important APIs and Data Structures
- `InstSimplify::{BeforeInline, AfterSimplifyCfg}` implements `MirPass` with distinct pass names.
- `InstSimplifyContext` holds `TyCtxt`, mutable `local_decls`, and the body typing environment.
- Statement-level simplifiers include boolean comparison folding, ref-deref folding, raw pointer aggregate simplification, cast simplification, repeated aggregate conversion, and repeat-one expansion.
- Terminator-level simplifiers include primitive clone lowering, `size_of_val`/`align_of_val` replacement, `raw_eq` lowering, intrinsic assert simplification, nounwind-call unwind pruning, and duplicate switch target simplification.
- `SimplifyUbCheck` replaces `Operand::RuntimeChecks(RuntimeChecks::UbChecks)` with a boolean constant unless `RustcPreserveUbChecks` is present.

## Control Flow
`run_pass` first optionally simplifies UB-check operands across the body. It then iterates every basic block, visiting assignment rvalues and applying local peephole rewrites. After statements, it mutates the terminator and may append replacement assignment statements before converting a call into `Goto`.

Examples include rewriting `Eq(x, true)` to `x`, `&(*p)` to `p`, `Aggregate(RawPtr, [ptr, ()])` to `PtrToPtr`, same-type casts to `Use`, integer transmute of equal width to `IntToInt`, large repeated arrays to `Repeat`, clone of trivially copyable immutable referents to a copy assignment, and calls to known non-unwinding functions to `UnwindAction::Unreachable`.

## Dependencies
The pass depends on MIR mutation APIs, type and layout queries, language items for `Clone`, `SizeOf`, and `AlignOf`, intrinsic lookup, validity requirements for UB-check intrinsics, `find_attr` on crate attributes, and `simplify_duplicate_switch_targets` from `crate::simplify`.

## Integration Points
The before/after modes let the pass canonicalize MIR both before inlining decisions and after CFG simplification exposes more patterns. It overlaps intentionally with GVN for repeated aggregates but runs at a lower opt level. It also prepares later passes by marking nounwind calls, simplifying intrinsic assertions into divergence or gotos, and lowering simple calls into assignments.

## Risks
Risks are mostly semantic over-simplification: retag behavior in `simplify_ref_deref`, preserving UB information for mismatched-size transmutes, avoiding layout cycles in `size_of_val`/`align_of_val`, ensuring `raw_eq` only lowers primitive-sized layouts, and not removing UB-check operands when the preservation attribute is set. Terminator rewrites must keep inserted statements ordered before replacing calls with gotos.

## Test and Build Signals
MIR-opt tests should cover each peephole pattern, both pass names, UB-check preservation, primitive clone calls, `raw_eq` layouts, intrinsic assertions that always panic or never panic, non-unwinding calls, and duplicate switch target cleanup. Build signals include changed intrinsic names, language item APIs, or layout validity APIs.
