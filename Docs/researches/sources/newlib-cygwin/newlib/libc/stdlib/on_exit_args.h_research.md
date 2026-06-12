# Research: sources/newlib-cygwin/newlib/libc/stdlib/on_exit_args.h

## Purpose
Declares the `_REENT_SMALL` static on-exit argument storage hook used by `on_exit` and related exit registration code.

## Important APIs/Data Structures
Provides the include guard and declares `extern struct _on_exit_args * const __on_exit_args` only under `_REENT_SMALL`.

## Control Flow
This header has no runtime control flow. It exposes a conditional symbol contract to compilation units that need to force or consume the static argument table.

## Dependencies
Includes `<reent.h>` for the `_on_exit_args` type.

## Integration Points
Included by `on_exit.c`; paired with `on_exit_args.c`, which defines the symbol. It keeps `_REENT_SMALL`-specific exit storage out of normal builds.

## Risks
Any mismatch between this declaration and the definition will surface as link or ABI errors. Conditional compilation means users must include it only where `_REENT_SMALL` behavior is relevant.

## Test/Build Signals
Preprocessor tests should confirm the declaration appears only for `_REENT_SMALL`. Link tests should verify `on_exit.o` pulls in `on_exit_args.o` when needed.
