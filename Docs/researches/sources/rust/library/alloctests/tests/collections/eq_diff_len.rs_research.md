# Research: sources/rust/library/alloctests/tests/collections/eq_diff_len.rs

## Purpose
Verifies that collection equality first handles length mismatches and does not call element comparison unnecessarily. It uses an element type whose equality and ordering panic.

## Important APIs/Data Structures
Local `Evil` implements `PartialEq`, `Eq`, `PartialOrd`, and `Ord`, with comparison operations designed to panic. Tests cover `Vec`, `HashSet`, `HashMap`, `BTreeSet`, `BTreeMap`, and `LinkedList`.

## Control Flow
Each test constructs two collections with different lengths containing `Evil` values, compares them for equality or inequality, and expects the length check to decide the result before any element comparison is invoked.

## Dependencies
Imports `std::cmp::Ordering` and standard collections `BTreeMap`, `BTreeSet`, `HashMap`, `HashSet`, and `LinkedList`.

## Integration Points
Protects equality implementations across multiple alloc/std collections. It is included through `collections/mod.rs`.

## Risks
The test relies on panic as a sentinel, so any code path that compares elements before checking length fails loudly. It does not test same-length comparison behavior.

## Test/Build Signals
Passing tests prove different-length equality is short-circuited for the listed collections. A failure usually appears as an unexpected panic from `Evil` comparison.
