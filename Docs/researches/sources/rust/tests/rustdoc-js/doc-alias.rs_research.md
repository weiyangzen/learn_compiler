# Research: sources/rust/tests/rustdoc-js/doc-alias.rs

## Purpose
Rust source fixture for rustdoc search behavior in `doc-alias.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Struct`, enum `Enum`, trait `Trait`, union `Union`, type `Target`, type `Typedef`, fn `method`, fn `function`, mod `Module`, const `ImplConstItem`, const `AssociatedConst`, const `Const`, static `Static`. Implementation blocks exercise `impl Struct`, `impl Trait for Struct`, `impl Enum`, `impl Union`. Documentation comments or notes provide rendered prose/link input such as: `Doc for `Struct``; `Doc for `Struct`'s `field``; `Doc for `Struct::ImplConstItem``.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Small fixture size means accidental edits can remove the only item that the assertion depends on.

## Test/Build Signals
Source is 98 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
