# Research: sources/nasm/asm/assemble.c

## Purpose
`assemble.c` is the NASM assembler backend core for sizing and emitting parsed instructions. It handles pseudo-ops (`DB`, `RES*`, `INCBIN`, `EQU`), instruction-template matching, prefix/address/operand-size setup, effective-address encoding, relocation output normalization, listing output, debug line/type notifications, and `TIMES` repetition. Its exported entry point in this file is `process_insn()`, which is called after parsing has produced an `insn`.

## Important APIs/Data Structures
- `process_insn(insn *ins)` dispatches one parsed instruction through sizing or final code generation depending on the current pass.
- `assemble(insn *)` emits bytes and relocation records on the final pass; `insn_size(insn *)` computes sizes and side effects for earlier passes.
- `struct out_data` is the central emission packet passed through `out()`, `lfmt->output()`, and `ofmt->output()`.
- `enum match_result` ranks template-match failures and successes so the best error can be reported.
- `struct itemplate` and `nasm_instructions[]` provide instruction encodings, operand constraints, and feature flags.
- `struct operand` fields such as `type`, `offset`, `segment`, `wrt`, `basereg`, `indexreg`, `scale`, `decoflags`, and `eaflags` drive relocation and ModRM/SIB generation.
- Internal helpers include `find_match()`, `matches()`, `calcsize()`, `gencode()`, `process_ea()`, `emit_prefixes()`, `emit_rex()`, `out_imm()`, and `out_reladdr()`.

## Control Flow
`process_insn()` records the current `location` on the instruction, handles `TIMES`, and chooses the non-final or final path. Non-final passes call `insn_size()`, then advance `location.offset`; final passes call `assemble()`, emit data, and also advance the offset.

`insn_size()` special-cases `I_none`, `I_EQU`, data-definition pseudo-ops, `INCBIN`, and then real instructions. Real instructions run `insn_early_setup()` to determine address and initial operand size, then `find_match()` chooses the best `itemplate`, `calcsize()` interprets template bytecode to determine length and side effects, and debug type metadata is recorded.

`assemble()` mirrors the same broad split but performs output. Data pseudo-ops walk `extop` lists via `out_eops()`. `INCBIN` opens/maps or buffers the referenced binary and emits raw data, using listing nesting for suppression. Real instructions repeat setup, template matching, `calcsize()`, possible `RESB` merge, and `gencode()`, which interprets the same template bytecode to emit prefixes, opcodes, immediates, relative addresses, ModRM/SIB bytes, displacement bytes, VEX/EVEX/REX encodings, and reserves.

`out()` normalizes output records before backend submission. It can flatten relocations that resolve to the current/fixed segment, warn on unsupported relocation widths, send data to the listing generator, emit debug line records on source/segment changes, split zero-fill for backends without arbitrary `OUT_ZERODATA`, reject real code in `[ABSOLUTE]` space, and update output offsets.

## Dependencies
This file depends on assembler-wide globals and APIs from `nasm.h`, `error.h`, `assemble.h`, `insns.h`, `tables.h`, `disp8.h`, `listing.h`, and `dbginfo.h`. It relies heavily on generated instruction tables (`nasm_instructions`, register flags/values, instruction names), output-format callbacks (`ofmt`), debug-format callbacks (`dfmt`), pass-state helpers (`pass_final()` and related functions), source-location helpers, global mode options (`globl`, `cpu`, `optimizing`), and listing callbacks (`lfmt`).

## Integration Points
- Parser/front-end integration is via `process_insn()` and the populated `insn`/`operand` structures.
- Symbol and expression integration comes through resolved operand segment/offset/WRT fields and forward-reference flags set earlier.
- Output formats receive normalized `struct out_data` records through `ofmt->output()` after legacy fields are prepared.
- Listing integration is synchronous: every output record is offered to `lfmt->output()`, and non-final listing can emit synthetic length records under `-Lp`.
- Debug integration uses `dfmt->linenum()`, `dfmt->debug_typevalue()`, and macro address tracking.
- CPU/directive integration affects matching through `cpu`, explicit `{rex,vex,evex,rex2}` prefixes, default BND behavior, and mode bits.

## Risks
- `calcsize()` and `gencode()` must stay bytecode-interpreter compatible; any table opcode change requires matching updates in both paths.
- Pass convergence depends on non-final size prediction matching final emission; jump relaxation, `TIMES`, `INCBIN`, and `RESB` merging are sensitive.
- Effective-address encoding handles 16/32/64-bit addressing, VSIB, MIB, EVEX broadcast/rounding, RIP-relative cases, and displacement compression, so small flag mistakes can silently emit wrong bytes.
- Prefix validation is split across matching, size calculation, and emission, increasing risk of duplicate or inconsistent diagnostics.
- Relocation flattening in `out()` is output-format sensitive; changing `OFMT_KEEP_ADDR`, `maxbits`, or segment semantics can alter object output.
- The file mutates `insn` during sizing and generation; callers using reused instruction structures must preserve or reinitialize fields carefully.

## Test/Build Signals
Useful checks include assembling representative 16/32/64-bit instruction sets, VEX/EVEX/APX/REX2 cases, high-byte register errors, jump-short relaxation boundaries, `TIMES`, `RES*`, `DB` strings/floats/numbers, `INCBIN` with offsets and repeats, relocations across and within sections, `[ABSOLUTE]`, listing output with `-L` options, and debug line output. A build should catch instruction-table opcode drift only if both size and generation paths are compiled; behavioral tests are needed to verify emitted bytes and relocation records.
