# Research: sources/rust/library/std/src/sys/env/common.rs

## Purpose
Defines the shared owned environment iterator used by platform environment backends that collect key/value pairs into a vector.

## Important APIs/Data Structures
`Env` wraps `vec::IntoIter<(OsString, OsString)>`, provides `Env::new`, `Debug`, `Iterator`, and is explicitly `!Send`/`!Sync`.

## Control Flow
Platform modules collect environment pairs into a vector, call `Env::new`, and iteration yields owned `(OsString, OsString)` pairs from the inner iterator.

## Dependencies
Depends on `OsString`, `Vec`, and formatting traits.

## Integration Points
Re-exported by Unix-like, Hermit, Motor, SGX, SOLID, UEFI, WASI, and Xous environment modules.

## Risks
Backends must clone or own values before constructing `Env`; this iterator does not protect against concurrent environment mutation by itself.

## Test/Build Signals
Iterator behavior follows `Vec::IntoIter`. Tests should check debug output and iteration over collected key/value pairs.
