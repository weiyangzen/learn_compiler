# Research: sources/meson/mesonbuild/wrap/__init__.py

## Purpose
This file defines wrap-mode policy for Meson's subproject and dependency fallback system. It describes how command-line `--wrap-mode` values affect downloads, fallback dependencies, copylibs, and promotion behavior.

## Important APIs/Data Structures
`WrapMode` is an `Enum` with `default`, `nofallback`, `nodownload`, `forcefallback`, and `nopromote`. `string_to_value` maps command-line strings to enum integer values. `WrapMode.__str__()` returns the enum name, and `WrapMode.from_string()` converts user-facing mode names to enum values.

## Control Flow
The file has no runtime side effects beyond defining the map and enum. Callers parse a string option, call `WrapMode.from_string()`, and pass the result into dependency fallback or wrap resolver logic. Resolver code later compares modes by identity, especially `nodownload` and `nopromote`.

## Dependencies
The only dependency is Python's `enum.Enum`.

## Integration Points
`mesonbuild/wrap/wrap.py` imports `WrapMode` for resolver behavior. Meson option parsing and dependency fallback logic use the same enum to decide whether subprojects may be downloaded, whether dependency fallbacks are allowed, whether external dependencies should be ignored, and whether nested subprojects should be promoted.

## Risks
`from_string()` indexes `string_to_value` directly, so invalid strings raise `KeyError` unless validation occurs upstream. The comments are part of the behavioral contract: changing enum semantics without updating option parsing and resolver checks would break user-visible `--wrap-mode` behavior.

## Test/Build Signals
Signals include wrap-mode CLI tests, dependency fallback tests, subproject resolver tests, and project tests that run with `--wrap-mode=nodownload`, `nofallback`, `forcefallback`, or `nopromote`.
