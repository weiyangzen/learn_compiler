# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-674-1.rs

## Purpose
checks alias extraction from `mozilla::Maybe` without leaking template parameters.

## Important APIs/Data Structures
module `root::mozilla`, struct `Maybe`, alias `Maybe_ValueType<T>`, and `CapturingContentInfo`.

## Control Flow
pure type/layout snapshot.

## Dependencies
depends only on Rust modules, generics, and primitive fields.

## Integration Points
integrates C++ nested template aliases into Rust module paths.

## Risks
risk is unresolved alias parameters or losing namespace qualification.

## Test/Build Signals
layout assertions for `CapturingContentInfo` and alias compilation are signals.
