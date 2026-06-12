# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF536.h

## Purpose

`cdefBF536.h` is a small ADSP-BF536 wrapper header. It states that the BF536 MMR space is identical to the BF537 processor and delegates all register pointer definitions to `cdefBF537.h`.

## Important APIs/Data Structures

The file defines no independent register pointer macros. Its effective API is the complete transitive surface of `cdefBF537.h`: the BF534 common MMR map plus BF536/BF537 EMAC pointer macros.

## Control Flow

Only preprocessor control exists: include guard, `#include <cdefBF537.h>`, and guard close. There are no functions, variables, or runtime branches.

## Dependencies

The wrapper depends on `cdefBF537.h`, which in turn includes `cdefBF534.h` and `defBF537.h`. Through those headers it inherits dependencies on BF534/BF537 address definitions, `cdef_LPBlackfin.h`, and optional MISRA diagnostic pragmas.

## Integration Points

BF536 code can include a BF536-named header while sharing the BF537 register map. This is important for chip-selection code and build systems that include headers based on the exact processor name but expect common BF536/BF537 EMAC and BF534-derived peripherals.

## Risks

The wrapper provides no BF536-specific validation; it assumes BF536 and BF537 are interchangeable at the MMR pointer level. Any BF537-specific address or peripheral difference not appropriate for BF536 would be inherited silently. Diagnostics and include traces may point to BF537 or BF534 rather than BF536.

## Test/Build Signals

A compile check should include `cdefBF536.h` and reference both inherited BF534 macros such as `pUART0_THR` or `pCAN_MC1` and BF537 EMAC macros such as `pEMAC_OPMODE` and `pEMAC_RXC_OK`. Successful preprocessing verifies the wrapper and transitive include chain.
