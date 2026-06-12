# Research: sources/newlib-cygwin/include/opcode/tic6x-control-registers.h

## Purpose

`tic6x-control-registers.h` is a macro-expanded control-register registry for TI C6X opcode support. It lists control register names with ISA availability, read/write capability, register number, and a mask/value field. The file is meant to be included after defining `CTRL`, not compiled as a standalone guarded header.

## Important APIs/Data Structures

The only interface is the repeated `CTRL(name, isa_variants, rw, regno, mask)` invocation. The comment states that `CTRL` consumes fields from `tic6x_ctrl` as defined in `tic6x.h`. The register name is supplied as an identifier. `isa_variants` omits the `TIC6X_INSN_` prefix, and `rw` omits the `tic6x_rw_` prefix, so includers usually paste or prefix these tokens.

The table includes base C62X registers such as `amr`, `csr`, `icr`, `ier`, `ifr`, `irp`, `isr`, `istp`, `nrp`, and `pce1`; C64X/C64XP registers such as `dnum`, `ecr`, `efr`, `gfpgfr`, `gplya`, `gplyb`, `ierr`, `ilc`, `itsr`, `ntsr`, `rep`, `rilc`, `ssr`, `tsch`, `tscl`, and `tsr`; and C67X floating-control registers `fadcr`, `faucr`, and `fmcr`.

## Control Flow

There is no runtime control flow. Compile-time inclusion expands the register list into whatever the includer needs: an enum, name table, permission table, or decoder mapping. The same numeric register slot can appear with different access semantics, notably `ecr` as write-only and `efr` as read-only at register number `0x1d`.

## Dependencies

The file depends entirely on the includer defining `CTRL` and on token names from `tic6x.h`, including ISA variant tokens and read/write enum tokens. It also depends on consumers respecting the documented prefix convention. The comment about `tscl` being read-write despite a manual table disagreement is part of the data contract and should be preserved.

## Integration Points

This file integrates with C6X assembler/disassembler support for instructions that reference control registers. It lets the same source data drive accepted register names, target-variant validation, read/write diagnostics, and register-number encoding. The ISA variant field is the connection point for target feature filtering.

## Risks

Because names are identifiers rather than strings, a malformed name can break macro expansion before semantic validation. The file has no include guard by design, so accidental inclusion without `CTRL` defined fails noisily, and repeated inclusion is expected only under controlled macro definitions. Access permissions are data-sensitive: changing `read`, `write`, or `read_write` can silently affect assembler diagnostics or disassembler acceptance. Shared register numbers, such as `ecr`/`efr`, require consumers to distinguish by access direction.

## Test/Build Signals

Build signals include successful inclusion under each intended `CTRL` definition. Functional tests should verify name lookup, register-number encoding, ISA-variant filtering, read/write permission diagnostics, and shared-number behavior for `ecr`/`efr`. A targeted test should assert that `tscl` is treated as read-write, matching the in-file correction comment.
