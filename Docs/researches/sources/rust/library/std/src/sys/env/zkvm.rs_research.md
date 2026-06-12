# Research: sources/rust/library/std/src/sys/env/zkvm.rs

## Purpose
Combines unsupported environment enumeration/mutation with a zkVM-specific `getenv` ABI lookup.

## Important APIs/Data Structures
Reuses `unsupported_env::{Env, env, setenv, unsetenv}` and defines `getenv(varname: &OsStr) -> Option<OsString>`.

## Control Flow
`getenv` asks `abi::sys_getenv` for the byte length. If it returns `usize::MAX`, the variable is absent. Otherwise it allocates enough zkVM words, calls `sys_getenv` again to fill them, slices the returned bytes, and converts to an `OsString` through the generic os-string buffer.

## Dependencies
Depends on zkVM `abi`, `WORD_SIZE`, `sys_alloc_words`, `FromInner`, `os_str::Buf`, and unsupported env fallback.

## Integration Points
Selected by `env/mod.rs` for zkVM. It pairs with zkVM args and allocator ABI integration.

## Risks
The code allocates ABI words and copies into a Vec for `OsString`. It assumes the second length matches the first. Enumeration and mutation remain unsupported.

## Test/Build Signals
Build signal is zkVM cfg. Tests should cover missing variables, exact word rounding, and returned byte preservation.
