# Research: sources/newlib-cygwin/winsup/cygwin/linux-locale-helpers/fetch-lc-def-codesets-from-linux

## Purpose

This Bash helper generates `lc_def_codesets.h`, a table of default locale codesets collected from a Linux system's installed locales.

## Important APIs/Data Structures

The script uses `rpm -q glibc`, `date`, `locale -a`, and an `awk` program. It emits `struct default_codeset_t` entries with `locale` and `codeset` fields. The generated output is redirected to `lc_def_codesets.h`.

## Control Flow

The script prints a C header prologue, enumerates locales, skips names without underscores and names with explicit codesets, runs `LC_CTYPE=<locale> locale -ck LC_CTYPE | grep charmap`, extracts the `charmap` value, normalizes `BIG5.*` to `BIG5`, prints table rows, and closes the array.

## Dependencies

Dependencies are Bash, GNU awk with `gensub`, `locale`, `grep`, `rpm`, and a Linux host with glibc locale data installed.

## Integration Points

This helper feeds Cygwin locale source generation rather than runtime libc behavior. The generated table is meant to be consumed by locale code that needs default codeset mappings.

## Risks

Risks include host-locale availability, distro-specific glibc package naming, reliance on GNU awk extensions, and generated data drift when Linux/glibc locale definitions change.

## Test/Build Signals

Build signals are a regenerated `lc_def_codesets.h` with valid C syntax and expected rows. Tests should run the script on the intended Linux reference host and compile a consumer of the generated header.
