# Research: sources/musl/tools/add-cfi.common.awk

## Purpose
This file post-processes assembly to add or share call-frame-information directives used by musl builds. This common script is shared by architecture-specific CFI filters, so its state model must remain compatible with each wrapper that includes it.

## Important APIs/data structures
file contains 26 configuration/script lines.

## Control flow
input assembly is scanned record by record, matched patterns update CFI state, and transformed assembly lines are printed with architecture-specific annotations.

## Dependencies
text stream format expected by musl build scripts.

## Integration points
invoked from musl configure/build/install flows rather than libc runtime.

## Risks
small text-processing changes can silently affect many generated build artifacts.

## Test/build signals
build signal: the owning musl or NASM build should complete the step that consumes this file; script signal: representative input streams or install destinations produce expected output without shell/awk/sed errors.
