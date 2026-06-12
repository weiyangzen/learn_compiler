# Research: sources/valgrind/VEX/priv/guest_generic_bb_to_IR.c

## Purpose

This file is the generic VEX front-end driver that turns guest machine-code bytes into an `IRSB`. It does not decode any architecture itself; instead it wraps an architecture-specific `DisOneInstrFn` with generic basic-block formation, optional trace chasing, preamble insertion, self-check generation for self-modifying code, and block-end cleanup.

## Important APIs/Data Structures

- `bb_to_IR(...)` is the exported entry point. It receives guest code, guest IP, architecture metadata, callbacks, guest-state IP/CM offsets, and returns a completed `IRSB` plus `VexGuestExtents` and translation statistics.
- `create_self_checks_as_needed(...)` patches reserved `NoOp` slots with checksum calls and invalidation exits when `needs_self_check` marks extents as needing runtime code checks.
- `disassemble_basic_block_till_stop(...)` repeatedly calls the supplied `dis_instr_fn`, inserts `IMark`s, verifies each instruction updates the guest IP, finalises `next/jumpkind/offsIP`, and runs `do_minimal_initial_iropt_BB`.
- `BlockEnd` classifies simplified block endings as `Be_Other`, `Be_Uncond`, or `Be_Cond` so the trace builder can chase known destinations.
- Guarding helpers (`expr_is_guardable`, `stmt_is_guardable`, `block_is_guardable`, `add_guarded_stmt_to_end_of`) support the conditional-branch `&&` idiom transformation.
- Checksum helpers `genericg_compute_checksum_4al*` and `genericg_compute_checksum_8al*` are clean helpers called from generated IR for self-checking translations.

## Control Flow

`bb_to_IR` initialises output counters and an empty `IRSB`, reserves 21 `NoOp` statements for up to three self-check extents, and optionally lets a caller-provided preamble complete the block before decoding. It then disassembles the initial block from delta zero.

The per-block loop in `disassemble_basic_block_till_stop` inserts an `IMark`, calls the guest decoder, fills in the instruction length, checks that the decoder left a `PUT(guest_IP)` as its last statement, updates the current extent, and decides whether to stop because the decoder requested `Dis_StopHere` or because the instruction budget was exhausted. Verbose-instruction hints reduce future budget to avoid oversized translations.

After the first block, `bb_to_IR` may chase known block ends while `vex_control.guest_chase` permits it, extents remain available, and at least three instruction slots remain. Unconditional known targets are appended directly via `concatenate_irsbs`. Conditional known targets are speculatively decoded on both side-exit and fall-through paths with diagnostics suppressed; if the pattern matches an `A && B` idiom, one path is normalised, guarded, and appended.

At the end, `create_self_checks_as_needed` asks the caller which extents need checking, computes expected checksums over aligned host words overlapping those guest bytes, and replaces reserved `NoOp`s with guest-state CMSTART/CMLEN writes, a clean checksum call, a compare, and an `Ijk_InvalICache` exit back to the first extent.

## Dependencies

The file depends on VEX IR definitions and constructors from `libvex_ir.h`, control and trace state from `main_globals.h`, utility/assertion support from `main_util.h`, the public driver declarations in `guest_generic_bb_to_IR.h`, and minimal IR optimisation from `ir_opt.h`. It is driven by an architecture-specific `DisOneInstrFn` and by callbacks supplied from higher VEX/Valgrind layers (`chase_into_ok`, `needs_self_check`, `preamble_function`).

## Integration Points

Architecture front ends integrate by implementing `DisOneInstrFn` and returning `DisResult` values that obey this file's contract: each decoded instruction appends IR to the current `IRSB`, leaves `irbb->next` alone, keeps `jumpkind` boring until the generic driver finalises the block, and ends each instruction with a `PUT` to the guest IP offset. Translation clients integrate through the callbacks controlling trace chasing, self-checking, and preamble insertion. Dispatch/invalidation integrates through guest-state `CMSTART`, `CMLEN`, and `IP` offsets.

## Risks

- The driver assumes the architecture decoder always emits a final `PUT(guest_IP)` and accurate instruction lengths; violations are caught by assertions but would otherwise misdirect control flow.
- Self-checking intentionally checks aligned host words that can include bytes before or after the translated range, which can cause unnecessary invalidations if neighbouring bytes change.
- Conditional trace extension is conservative but complex: it relies on recognisable post-optimisation IR shapes, absence of hidden PC writes, and guardability of all appended statements.
- The guardability logic excludes memory loads/stores, dirty calls, and trapping primops; new IR statement or expression tags must be added deliberately or they will panic.
- Checksum functions are performance-sensitive clean helpers and have separate 32-bit/64-bit host variants, so ABI or calling-convention changes can break runtime checks.

## Test/Build Signals

Useful signals are successful VEX builds across 32-bit and 64-bit hosts, architecture front-end tests that exercise `bb_to_IR`, and Valgrind runs involving self-modifying code, cache invalidation, and trace chasing. Enabling `VEX_TRACE_FE` should show sensible `IMark`, block-end, and trace-extension output. Regression tests should include conditional-branch patterns that should and should not be folded into the `&&` transform, plus decoder error paths where speculative branches should not print SIGILL diagnostics.
