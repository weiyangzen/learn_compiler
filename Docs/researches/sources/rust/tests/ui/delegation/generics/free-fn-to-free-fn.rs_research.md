# Research: sources/rust/tests/ui/delegation/generics/free-fn-to-free-fn.rs

## Purpose
This negative test checks diagnostics for delegated generic free functions when callers provide invalid explicit lifetimes or fail trait bounds.

## Important APIs/Data Structures
`to_reuse` defines const generic `consts`, late-bound lifetime `late`, and bounded generic `bounds<T: Clone>`. All are delegated at module scope.

## Control Flow
`main()` calls `late::<'static>(&0u8)` even though delegated `late` takes no explicit lifetime arguments, then calls `bounds(S)` where `S` does not implement `Clone`.

## Dependencies
It uses `fn_delegation`, const generics, late-bound lifetimes, and trait bounds.

## Integration Points
The file validates error reporting after free-function delegation preserves generic parameter kinds and bounds.

## Risks
If late-bound lifetime argument diagnostics change, the annotation may need updating while the semantic test remains valid.

## Test/Build Signals
Expected signal is compile failure for excess lifetime arguments and unsatisfied `Clone`.
