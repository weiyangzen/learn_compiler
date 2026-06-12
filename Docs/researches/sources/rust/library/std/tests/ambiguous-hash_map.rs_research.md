# Research: sources/rust/library/std/tests/ambiguous-hash_map.rs

## Purpose
This is a regression test for macro name resolution. It ensures that a local `hash_map!` macro brought into scope through a glob import is not made ambiguous by a macro of the same name from `std`.

## Important APIs/Data Structures
The file defines a private `module` containing `macro_rules! hash_map` and re-exports it with `pub(crate) use hash_map`. The crate root imports `use module::*;` and invokes `hash_map! {}` from `main`.

## Control Flow
There is no runtime control flow beyond `main` invoking the macro. The meaningful path is compile-time name lookup: the glob import makes the local macro visible, and the invocation must resolve to that macro without an ambiguity error.

## Dependencies
The test depends only on Rust macro resolution and prelude/std macro visibility. It does not import full project helpers or external crates.

## Integration Points
It integrates with the compiler's resolver and the standard library macro namespace. The regression reference in the comments ties it to issue 147971, where std macro availability could interfere with local macro imports.

## Risks
The risk is a resolver regression that treats same-named std macros and glob-imported local macros as equally viable, producing ambiguity or selecting the wrong macro. Because the macro body is empty, this test only checks resolution, not expansion behavior.

## Test/Build Signals
Success is compilation. The executable has no assertions; any failure would appear as a compile-time macro resolution error.
