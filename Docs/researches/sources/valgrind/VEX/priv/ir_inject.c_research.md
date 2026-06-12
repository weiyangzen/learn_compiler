# Research: sources/valgrind/VEX/priv/ir_inject.c

## Purpose

`ir_inject.c` builds small IR fragments from an `IRICB` control block for VEX testing. It lets external test drivers ask VEX to inject IR for value-bit tests and IR optimizer folding tests, rather than relying on guest instruction decoding to produce a specific expression shape.

The file is explicitly test-oriented. Its header comment warns that applications using IR injection should run with `--vex-guest-chase=no` so `vex_inject_ir` is not called speculatively.

## Important APIs/Data Structures

- `LibVEX_InitIRI(const IRICB *iricb_in)` copies the caller-provided injection control block into the file-local static `the_iricb`.
- `vex_inject_ir(IRSB *irsb, IREndness endian)` dispatches on `the_iricb.kind` and appends generated statements to the given block.
- `IRICB`, `IRICB_vbit_payload`, and `IRICB_iropt_payload` drive all behavior. The file treats the payload as trusted test input but still checks important arity and type assumptions with `vassert`.
- Internal load/store helpers normalize special VEX memory representations: `Ity_D64` is loaded/stored via `Ity_I64` reinterpret ops, `Ity_I1` is loaded/stored as a 32-bit memory value, and 128-bit values are split into two 64-bit memory operations.
- Local convenience macros (`mkU*`, `unop`, `binop`, `triop`, `qop`, `stmt`) wrap common IR constructors.

## Control Flow

Initialization is simple: `LibVEX_InitIRI` copies the complete `IRICB` into `the_iricb`.

For value-bit injection, `vex_inject_ir_vbit` reads operand descriptors from `the_iricb.vbit`, optionally creates a rounding-mode constant, loads one to four operands from the provided host addresses, constructs the requested unary, binary, ternary, or quaternary `IROp` expression, and stores the result back to the requested result address. Immediate operands are supported only at fixed positions for arities two, three, and four.

For optimizer-folding injection, `vex_inject_ir_iropt` reads one or two integer-like operands from host memory as constants, constructs the requested unary or binary expression, and either stores the unfurled expression result to `result_nofold` or calls `foldIRExpr` and stores the folded constant to `result_fold`. If folding is enabled but the result is not a constant, it prints a diagnostic and stores a placeholder `Ity_I32` zero.

The load/store helpers choose address constant width from host word size and split 128-bit integer, floating, and decimal values into high/low 64-bit halves according to guest endianness.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `main_util.h`, and `main_globals.h`.

It depends on constructors and helpers implemented in `ir_defs.c`, including `IRExpr_*`, `IRConst_*`, `IRStmt_Store`, `addStmtToIRSB`, `sizeofIRType`, and `typeOfIRExpr`. It also depends on `foldIRExpr`, `vex_control.iropt_fold_expr`, `VEX_HOST_WORDSIZE`, `RegWord`, and utility routines such as `vassert`, `vpanic`, `vex_printf`, `ppIRStmt`, and `ppIROp`.

## Integration Points

The public entry points integrate with the wider LibVEX injection/testing path. A test harness initializes the global injection control block through `LibVEX_InitIRI`, then the translation path calls `vex_inject_ir` to append the requested statements into an `IRSB`.

`vex_inject_ir_vbit` is tied to VEX's value-bit testing layout: it interprets input and output addresses from the control block and emits IR that loads those values, applies a selected `IROp`, and stores the result. `vex_inject_ir_iropt` is tied to the optimizer's constant folder via `foldIRExpr` and the `vex_control.iropt_fold_expr` flag.

## Risks

- The file dereferences host addresses from the control block directly. Bad test input can cause invalid memory access or generate IR with nonsensical addresses.
- Immediate handling has narrow supported positions and types. The arity-specific assertions prevent some misuse, but there are apparent copy-paste checks in the three- and four-operand immediate assertions that reference earlier operand type fields, so changes here need careful review.
- The 128-bit load/store splitting logic is endian-sensitive. Reversing high/low half construction would silently corrupt injected test values.
- `Ity_I1` and `Ity_D64` receive special memory treatment. Any change in VEX's external test memory layout or selector support for decimal floating point would need coordinated updates.
- In the optimizer path, a non-constant folded result is replaced with `mkU32(0)`. That is acceptable as a test fallback signal only if consumers interpret the preceding diagnostic correctly.

## Test/Build Signals

No build or tests were run for this report. Good verification signals would include compiling with IR injection enabled, running value-bit tests across little- and big-endian guest configurations, checking 1-, 8-, 16-, 32-, 64-, and 128-bit values, exercising decimal floating-point and boolean memory handling, and running optimizer-folding tests with `vex_control.iropt_fold_expr` both off and on.

Failures are likely to appear as failed `vassert`s for unsupported arities or immediate positions, `vpanic("unsupported operator")`, mismatched stored results, or diagnostics of the form that an `IROp` was not folded.
