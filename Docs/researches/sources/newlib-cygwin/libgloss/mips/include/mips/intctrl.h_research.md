# Research: sources/newlib-cygwin/libgloss/mips/include/mips/intctrl.h

## Purpose
Declares OS- or board-replaceable MIPS interrupt controller hooks for patching vectors, masking interrupts, and acknowledging interrupts.

## Important APIs/Data Structures
Declares `_mips_intpatch(index, handler, k1_to_kscratch1)`, `_mips_intmask(index, enable)`, and `_mips_intack(index)`. The `index` contract maps SW0 to index 0, HW5 to index 7, and can also represent EIC vector numbers.

## Control Flow
This header has no runtime logic. Each declaration is guarded by `#ifndef` on the function-like macro name so downstream systems can replace the implementation with macros or custom declarations.

## Dependencies
Includes `<mips/hal.h>`, `<stdint.h>`, and `<stdbool.h>`. It uses `reg_t`, `_MIPS_HAL_NOMIPS16`, `uintptr_t`, and `bool`.

## Integration Points
Integrated by exception/vector setup code that patches template interrupt vector code and by board support code that needs to expose mask/ack semantics without binding to one interrupt controller implementation.

## Risks
The API assumes index numbering and vector patch semantics that must be shared with the assembly vector template. Incorrect `k1_to_kscratch1` use can corrupt `k1` during interrupt entry.

## Test/Build Signals
Builds should confirm declarations are not duplicated when an OS overrides them. Runtime signals are vector patch tests, mask/unmask state preservation, and interrupt acknowledge behavior on both legacy interrupt and EIC configurations.
