# Research: sources/rust/src/tools/clippy/clippy_lints/src/pass_by_ref_or_value.rs

## Purpose

Implements two pedantic API-shape lints: large Copy types passed by value and small Copy types passed by shared reference.

## Important APIs/Data Structures

`PassByRefOrValue` stores size thresholds and an exported-API guard from `Conf`. `check_poly_fn` performs the argument analysis for functions and trait items.

## Control Flow

For each eligible Rust ABI function, the pass skips exported APIs when configured, gathers output lifetimes, then analyzes inputs. Shared references to small Copy types can suggest passing by value unless their lifetime is tied to the return, raw pointers escape, or unsafe function-pointer coercions appear. Large Copy aggregate values can suggest passing by reference unless the parameter is mutable or `self`.

## Dependencies

Depends on Clippy config, rustc ABI/function metadata, layout queries, lifetime-region analysis, Copy detection, raw-pointer adjustment scans, snippets, and diagnostics.

## Integration Points

Standalone late pass over trait items and functions. It excludes closures, non-Rust ABI functions, trait impl methods, trait definitions in some contexts, proc-macro derives, and always-inline functions.

## Risks

This lint is target-dependent and API-sensitive. Lifetime and raw-pointer heuristics are conservative but not complete; suggestions may be unsuitable for address-sensitive unsafe code.

## Test/Build Signals

Signals include UI tests for threshold configuration, 32-bit/64-bit target sizes, exported API suppression, returned references, raw pointer escapes, mutable/self params, and trait item handling.
