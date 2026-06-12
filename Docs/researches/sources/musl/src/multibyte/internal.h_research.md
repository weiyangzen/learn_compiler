# Research: sources/musl/src/multibyte/internal.h

## Purpose
- Declares internal multibyte conversion constants, decoder tables, and helper macros shared by the UTF-8 conversion routines.
- Source shape: `.h` file with 24 lines and 777 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- No C-level exported function definitions were detected; this file is primarily data, declarations, or assembly entry glue.
- Top-level data/declarations: `bittab`.
- Important macros/constants visible in the file: `bittab`, `OOB`, `R`, `FAILSTATE`, `SA`, `SB`, `CODEUNIT`, `IS_CODEUNIT`.
- Direct includes: `stdint.h`, `features.h`, `locale_impl.h`.

## Control flow
- Control flow is intentionally absent or minimal; the file contributes constants, declarations, or tables consumed by neighboring implementation units.
- Detected flow features: for-loops, hidden libc symbols.
- Notable calls or callees in the body: `OOB`, `R`, `CODEUNIT`, `IS_CODEUNIT`.

## Dependencies
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `features.h` is included directly by this source.
- `locale_impl.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `OOB`, `R`, `CODEUNIT`, `IS_CODEUNIT`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Neighboring C files include this header to share table layouts and extern declarations; changing it affects all consumers compiled against the same private ABI.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.
