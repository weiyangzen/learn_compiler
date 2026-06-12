# Research: sources/meson/test cases/frameworks/15 llvm/meson_options.txt

## Purpose
Declares project options for `15 llvm`, letting the Meson test harness exercise option parsing, defaults, and validation in a framework dependency integration test.

## Important APIs/Data Structures
Option name(s): `method`, `link-static`. Option type(s): `combo`, `boolean`. Default/value expression(s): `false`.

## Control Flow
Meson loads this file before evaluating the project build definition, registers each option, and later resolves `get_option()` calls from the matching `meson.build` files.

## Dependencies
Depends on Meson's option parser and the companion `meson.build` files that read or intentionally misuse these options.

## Integration Points
Integrates with the test case `15 llvm` as the option contract consumed by setup, configure, or subproject evaluation.

## Risks
Invalid type/value combinations are often intentional in these fixtures; changes to option validation can alter whether the failure is reported at option load time or during build-file evaluation.

## Test/Build Signals
A useful signal is that Meson reports the expected option parsing behavior and that every companion `get_option()` lookup resolves or fails as the test expects.
