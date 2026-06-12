# Research: sources/nasm/autoconf/helpers/config.sub

## Purpose
GNU config helper that validates and canonicalizes user-supplied CPU/vendor/OS configuration names.

## Important APIs/data structures
Uses parsed fields `field1` through `field4`, `basic_machine`, `basic_os`, `cpu`, `vendor`, `kernel`, and `os`. Large case tables encode supported aliases, CPUs, vendors, kernels, and operating systems.

## Control flow
Parses help/version/timestamp options, validates the number of arguments, splits the input on `-`, canonicalizes aliases and component forms, rejects invalid combinations, and prints the canonical configuration.

## Dependencies
Bundled GNU config script with timestamp `2022-01-03`. It uses portable shell and basic utilities only.

## Integration points
Used by Autoconf canonicalization through NASM's helper directory, especially when `configure --host` or `--build` is supplied.

## Risks
New architecture and OS names require script updates. Rejecting a valid but newer tuple can block configuration even if NASM itself could build.

## Test/build signals
Validation includes `./config.sub x86_64-linux-gnu`, target aliases used by NASM build matrices, and configure runs with explicit `--host` values.
