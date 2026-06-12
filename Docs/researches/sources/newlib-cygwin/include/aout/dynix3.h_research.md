# Research: sources/newlib-cygwin/include/aout/dynix3.h

## Purpose
This header defines Sequent Symmetry Dynix 3.x a.out specifics. It replaces the generic external exec header with a Dynix-specific 128-byte header and supplies magic values plus file offset and address macros.

## Important APIs/Data Structures
The macro `external_exec` is redirected to `dynix_external_exec`. `struct dynix_external_exec` contains normal a.out fields plus global code/data/descriptor areas, shared data and shared bss sizes, shared-data relocation size, bootstrap bytes, reserved bytes, and version. Magic constants include `OMAGIC`, `ZMAGIC`, `XMAGIC`, and `SMAGIC`. Offset/address macros include `N_ADDRADJ`, `N_TXTOFF`, `N_DATOFF`, `N_SHDATOFF`, `N_TRELOFF`, `N_DRELOFF`, `N_SHDRELOFF`, `N_SYMOFF`, `N_STROFF`, `N_TXTADDR`, and `N_TXTSIZE`.

## Control Flow
All behavior is preprocessor-based. Magic validation accepts object, demand-loaded, invalid-page-at-zero, and standalone forms. Address adjustment applies to `ZMAGIC` and `XMAGIC`. Offsets are computed by walking text, data, shared data, text relocations, data relocations, shared-data relocations, symbols, and strings in order.

## Dependencies
This header assumes generic a.out macros such as `N_MAGIC`, `N_TXTSIZE`, `TEXT_START_ADDR`, and internal fields such as `a_text`, `a_data`, `a_shdata`, `a_trsize`, `a_drsize`, `a_shdrsize`, and `a_syms` are available to consumers.

## Integration Points
It is a target override for BFD or similar a.out readers dealing with Dynix 3.x binaries. It plugs into generic code by redefining `external_exec` and the section offset/address macro family.

## Risks
The file comments note that shared data fields were supported by compiler programs but not by the Dynix 3.1 kernel, so object producers and runtime behavior may disagree. Any consumer that assumes the generic 32-byte exec header will misread Dynix files.

## Test/Build Signals
Tests should validate the 128-byte header size, accepted and rejected magic values, and section offset progression with nonzero shared data and shared relocation sizes. Build failures may indicate that the target's internal exec representation lacks the Dynix-specific fields used by the macros.
