# Research: sources/valgrind/VEX/priv/ir_defs.c

## Purpose

`ir_defs.c` is the core implementation file for VEX IR object support. It supplies pretty-printers, constructors, deep-copy routines, primitive-operation typing, block/type-environment helpers, flatness checks, full `IRSB` sanity checking, and small equality/size/helper APIs used by front ends, optimizers, and host back ends.

The file does not translate guest code or emit host code directly. Instead, it defines the shared behavioral contract for the IR nodes declared in `libvex_ir.h`, so the rest of VEX can allocate, inspect, print, copy, type-check, and validate IR consistently.

## Important APIs/Data Structures

- Pretty-printers: `ppIRType`, `ppIRConst`, `ppIRCallee`, `ppIRRegArray`, `ppIRTemp`, `ppIROp`, `ppIRExpr`, `ppIRStmt`, `ppIRSB`, plus printers for effects, CAS, guarded load/store, jump kinds, and memory-bus events.
- Constructors: `IRConst_*`, `mkIRCallee`, `mkIRRegArray`, `IRExpr_*`, `mkIRExprVec_*`, `emptyIRDirty`, `mkIRCAS`, `mkIRPutI`, `mkIRStoreG`, `mkIRLoadG`, `IRStmt_*`, `emptyIRTypeEnv`, and `emptyIRSB`.
- Copy routines: `shallowCopyIRExprVec`, `deepCopyIRExprVec`, `deepCopyIRConst`, `deepCopyIRCallee`, `deepCopyIRRegArray`, `deepCopyIRExpr`, `deepCopyIRDirty`, `deepCopyIRCAS`, `deepCopyIRPutI`, `deepCopyIRStmt`, `deepCopyIRTypeEnv`, `deepCopyIRSB`, and `deepCopyIRSBExceptStmts`.
- Type APIs: `typeOfPrimop`, `primopMightTrap`, `typeOfIRTemp`, `typeOfIRConst`, `typeOfIRLoadGOp`, `typeOfIRExpr`, and `isPlausibleIRType`.
- Validation APIs: `isFlatIRStmt`, `isFlatIRSB`, and `sanityCheckIRSB`.
- Miscellaneous helpers: `addStmtToIRSB`, `newIRTemp`, `eqIRConst`, `eqIRRegArray`, `sizeofIRType`, `integerIRTypeOfSize`, `mkIRExpr_HWord`, `unsafeIRDirty_0_N`, `unsafeIRDirty_1_N`, `mkIRExprCCall`, and `eqIRAtom`.

The main data structures are the IR node families from `libvex_ir.h`: `IRConst`, `IRCallee`, `IRRegArray`, `IRExpr`, `IRDirty`, `IRCAS`, `IRPutI`, `IRStoreG`, `IRLoadG`, `IRStmt`, `IRTypeEnv`, and `IRSB`.

## Control Flow

The file is organized as a set of switch-driven services over IR tags and opcodes. Pretty-printers dispatch on enum tags and recursively print child expressions/statements. Constructors allocate VEX-managed objects with `LibVEX_Alloc_inline`, fill tag-specific fields, and apply local assertions where the representation has cheap invariants.

Deep-copy control flow mirrors the IR tree shape. Each `deepCopy*` function switches on the source tag and recursively reconstructs children, preserving scalar metadata such as temp numbers, offsets, endianness, jump kinds, and callee metadata.

`typeOfPrimop` is a large opcode table. It initializes all output types to `Ity_INVALID`, then maps each `IROp` to result and operand types using local arity macros. `typeOfIRExpr` delegates op expressions to that table and handles non-op expression kinds directly.

`sanityCheckIRSB` performs block validation in phases. It first checks block and temp-environment bounds, optionally enforces flat IR via `isFlatIRStmt` and an atomic `next`, then walks statements in order to catch temp use-before-def and multiple assignment, and finally type-checks every statement and the block exit fields.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, and `main_util.h`. It relies on:

- `LibVEX_Alloc_inline` for all heap-style IR allocation.
- `vassert`, `vpanic`, `vex_printf`, `toBool`, `UNLIKELY`, `isIRAtom`, and `is_IRExpr_VECRET_or_GSPTR` utility behavior.
- The enum and struct definitions in `libvex_ir.h`, including `IROp`, `IRType`, `IRExprTag`, `IRStmtTag`, `IRLoadGOp`, and `IRJumpKind`.
- Host/guest word-size assumptions through `RegWord`, `HWord`, and the `guest_word_size` argument used by validation.

## Integration Points

This file is a central dependency for almost every VEX phase that touches IR. Guest front ends use the constructors and `newIRTemp` while building `IRSB`s. Optimization passes use type queries, equality helpers, copy constructors, and sanity checks. Host instruction selectors depend on the type and size tables to interpret operations and memory widths. Debug, trace, and failure paths use the pretty-printers.

`ir_inject.c` uses constructors, `addStmtToIRSB`, `typeOfIRExpr`, `sizeofIRType`, and `foldIRExpr`-related IR behavior. `ir_match.c` uses `eqIRConst` and the expression tags defined here. Any new `IROp`, `IRExpr`, `IRStmt`, or type added to `libvex_ir.h` generally requires synchronized updates in this file.

## Risks

- Opcode table drift is the main maintenance risk. Adding an `IROp` without updating `ppIROp`, `typeOfPrimop`, `primopMightTrap`, and any relevant sanity logic can cause panics, bad typing, or unhelpful diagnostics.
- `typeOfPrimop` is both large and manually grouped. A single wrong operand or result type can let malformed IR through or reject valid generated IR.
- Constructors are not full validators. Many invariants are deferred to `sanityCheckIRSB`, so callers can build invalid IR that only fails later.
- The flatness checker assumes VEX's canonical flattened IR shape: most statement operands must be atoms, while `Ist_WrTmp` may carry one non-atomic root whose children are atomic. Passes that generate nested expressions must re-flatten before requiring flat IR.
- Deep-copy routines preserve temp numbers rather than remapping them. That is correct for cloning a block but risky if callers expect temp namespace isolation.
- `IRStmt_NoOp` returns a static singleton, unlike most constructors. Callers must not mutate the returned statement as if it were a private allocation.

## Test/Build Signals

No build or tests were run for this report. Strong source-level signals are the explicit panic paths in `ppIROp`, `typeOfPrimop`, `primopMightTrap`, `typeOfIRExpr`, `tcExpr`, and `tcStmt`.

Useful verification after changes would include compiling all VEX targets, running IR sanity checks with `require_flat` both enabled and disabled, exercising representative integer, floating, decimal, vector, CAS, LLSC, guarded load/store, dirty-call, and exit statements, and ensuring pretty-printers can print any newly added enum case without reaching `vpanic`.
