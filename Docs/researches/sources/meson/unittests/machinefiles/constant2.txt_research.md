# Research: sources/meson/unittests/machinefiles/constant2.txt

## Purpose
This file is a Meson machine-file fixture for testing constant expressions, path joining, array composition, and special machine-file tokens. It relies on a `compiler` constant supplied elsewhere and then builds derived constants, properties, and binary definitions.

## Important APIs/Data Structures
- `[constants]` defines `toolchain = '/toolchain/'` and `common_flags = ['--sysroot=' + toolchain / 'sysroot']`.
- `[properties]` defines `c_args`, `cpp_args`, and path-like values using `@GLOBAL_SOURCE_ROOT@`, `@DIRNAME@`, and escaped `@@DIRNAME@@`.
- `[binaries]` defines `c = toolchain / compiler`, combining a local path constant with an externally supplied constant.
- Important syntax features include string concatenation with `+`, path joining with `/`, list literals, references to earlier constants/properties, and token substitution.

## Control Flow
There is no runtime control flow, but there is parse-time dependency order. Meson's machine-file parser evaluates constants first, then uses those values in later expressions. `common_flags` depends on `toolchain`; `c_args` depends on `common_flags`; `cpp_args` depends on `c_args`; and the `c` binary depends on both `toolchain` and `compiler`.

## Dependencies
This fixture depends on a separate machine file defining `compiler`, such as `constant1.txt`. It also depends on Meson's machine-file expression evaluator supporting constants across files, path operations, list concatenation, and token expansion for source root and current machine-file directory.

## Integration Points
The fixture integrates with `MachineFileParser` and tests around native/cross-file loading. It exercises machine-file data consumed by Meson environment setup: compiler binaries from `[binaries]`, compiler arguments from `[properties]`, and source-relative paths expanded from global or file-relative tokens.

## Risks
- Missing or late definition of `compiler` should produce a parser/evaluation failure.
- Token escaping is subtle: `@DIRNAME@` should expand, while `@@DIRNAME@@` should remain a literal-style escaped token.
- Path joining must be platform-aware enough for tests but stable enough for exact expectations.
- If properties are evaluated before constants or if cross-file constant scope changes, this fixture will catch the regression.

## Test/Build Signals
The expected parse signal is a C binary path composed from `/toolchain/` and `gcc`, sysroot flags derived from `/toolchain/sysroot`, C++ args extending C args, and correct substitution behavior for `@GLOBAL_SOURCE_ROOT@`, `@DIRNAME@`, and escaped token text.
