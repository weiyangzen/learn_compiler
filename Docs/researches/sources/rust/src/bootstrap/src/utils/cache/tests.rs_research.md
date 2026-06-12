# Research: sources/rust/src/bootstrap/src/utils/cache/tests.rs

## Purpose
This file verifies the string interning behavior implemented in `cache.rs`, including global interner dereferencing and borrowed/owned unification.

## Important APIs and Data Structures
The tests use `Interner::default`, `Interner::intern_str`, the global `INTERNER`, `Interned<String>` equality, private `TyIntern`, and private `Internable`.

## Control Flow
`test_string_interning` interns equal and different strings in a local interner and compares interned indexes. `test_interned_equality` uses the global `INTERNER` because comparing `Interned<String>` with `&str` dereferences through the global cache. `test_ty_intern_intern_borrow` checks that `intern_borrow` and owned `intern` return the same handle for the same string and that `get` returns the stored value.

## Dependencies
The file depends only on the sibling cache module and standard assertions. It imports `PathBuf` but does not use it in the current tests.

## Integration Points
These tests protect behavior used by any bootstrap code that relies on interned string identity or cheap equality. The global-interner comparison test is especially tied to `Interned<String>`'s `PartialEq<&str>` and `Deref` implementations.

## Risks
The tests do not exercise ordering, hashing, `Default`, `AsRef`, thread safety, or the `Cache` step-output store. They also do not test lifetime safety directly, which is the main subtle implementation risk in `Interned<T>`.

## Test and Build Signals
Expected signals are stable equality for equal strings, inequality for distinct strings, successful `&str` comparison through `INTERNER`, and shared handles for borrowed and owned interning.
