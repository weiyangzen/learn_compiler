# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-544-stylo-creduce-2.rs

## Purpose
covers Stylo reduction involving opaque arrays and self aliases.

## Important APIs/Data Structures
`__BindgenOpaqueArray<T>`, struct `Foo`, aliases `Foo_FirstAlias` and `Foo_SecondAlias`, and `Default for Foo`.

## Control Flow
opaque-array default creates default-filled arrays; `Foo::default` zeroes its storage.

## Dependencies
depends on const generics, derives, `MaybeUninit`, and `write_bytes`.

## Integration Points
integrates bindgen alias analysis for reduced Stylo C++ patterns.

## Risks
risk is recursive/self alias handling and zero-sized opaque array representation.

## Test/Build Signals
compilation of aliases and defaults is the principal signal.
