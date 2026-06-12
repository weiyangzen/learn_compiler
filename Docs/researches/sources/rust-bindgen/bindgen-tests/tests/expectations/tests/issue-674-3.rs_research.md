# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-674-3.rs

## Purpose
checks pointer-type alias generation for hashtable-like templates.

## Important APIs/Data Structures
`nsRefPtrHashtable`, alias `nsRefPtrHashtable_UserDataType<PtrType> = *mut PtrType`, struct `a`, and `nsCSSValue`.

## Control Flow
no runtime behavior; pointer alias is compile-time only.

## Dependencies
depends on raw mutable pointers and root module paths.

## Integration Points
integrates template typedefs that transform parameters into pointer types.

## Risks
risk is losing pointer indirection or binding the alias to the wrong module scope.

## Test/Build Signals
layout assertions for `a` and `nsCSSValue` plus alias compilation are signals.
