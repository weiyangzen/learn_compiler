# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF536.h

## Purpose

`defBF536.h` is the ADSP-BF536 device definition shim. Instead of defining its own register map, it states that BF536 has an MMR space identical to the BF537 processor and includes `<defBF537.h>`. Its purpose is to give BF536-targeted code a canonical device header name while reusing the BF537 register and bit definitions.

The header is guarded by `_DEF_BF536_H` and otherwise contains only licensing comments, a short description, the BF537 include, and the closing guard.

## Important APIs/Data Structures

This file exports no unique register macros, data structures, functions, typedefs, or variables. Its effective API is the complete macro set exported by `<defBF537.h>`, made available to code that includes `defBF536.h`.

The only local symbols are:

- `_DEF_BF536_H`, the include guard.
- The include dependency on `defBF537.h`, which supplies the actual MMR address and bit-mask definitions.

## Control Flow

The control flow is minimal preprocessor flow:

1. The include guard checks `_DEF_BF536_H`.
2. `_DEF_BF536_H` is defined on first inclusion.
3. `<defBF537.h>` is included.
4. The guard closes.

There is no runtime behavior and no conditional chip detection in this wrapper.

## Dependencies

- Depends directly on `<defBF537.h>` being available in the compiler include path.
- Inherits all dependencies, compiler assumptions, macros, aliases, and risks from `defBF537.h`.
- Depends on the hardware compatibility assertion that BF536 and BF537 share an identical MMR space.

## Integration Points

This wrapper integrates with target-selection code that chooses headers by processor model. BF536 code can include `defBF536.h` without knowing that the definitions are sourced from the BF537 map. Build systems and board support packages can therefore preserve a BF536-specific include path while avoiding duplicated register definitions.

It also creates an integration dependency: any correction to BF536 register definitions must generally happen in `defBF537.h`, because this file has no local register constants to adjust.

## Risks

- If BF536 differs from BF537 in any register, bit field, package option, or documented erratum, this wrapper would hide the difference and expose the wrong constants.
- Consumers searching this file will not see the actual register API; they must follow the include to `defBF537.h`.
- Include-order problems or a missing BF537 header break BF536 builds completely.
- Because the wrapper has no chip-family warning or feature guards, misuse is only caught if higher-level target selection is correct.

## Test/Build Signals

Useful validation signals are:

- Compile a BF536-targeted translation unit that includes `defBF536.h` and references representative BF537-provided macros, confirming the include path resolves correctly.
- Preprocess the same unit to verify `defBF537.h` content is visible through the wrapper.
- Build BF536 board support or libgloss startup code that configures common peripherals, since all actual register constants are inherited.
- When updating BF537 definitions, run BF536 builds as well, because this wrapper makes BF536 sensitive to every BF537 register-map change.
