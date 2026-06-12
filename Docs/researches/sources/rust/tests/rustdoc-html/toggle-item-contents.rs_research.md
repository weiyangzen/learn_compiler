# Research: sources/rust/tests/rustdoc-html/toggle-item-contents.rs

## Purpose
Rustdoc HTML regression test for `toggle-item-contents`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `PubStruct`, struct `BigPubStruct`, struct `PrivStruct`, enum `Enum`, enum `EnumStructVariant`, enum `LargeEnum`, trait `Trait`, trait `GinormousTrait`, trait `HugeTrait`, trait `GiganticTrait`, trait `BigTrait`, union `BigUnion`, union `Union`, type `A`, and additional declarations.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=2, `count`=11, `has`=21. Primary checked output targets include `toggle_item_contents/struct.PubStruct.html`, `-`, `toggle_item_contents/struct.BigPubStruct.html`, `toggle_item_contents/union.BigUnion.html`, `toggle_item_contents/union.Union.html`, `toggle_item_contents/struct.PrivStruct.html`, `toggle_item_contents/enum.Enum.html`, `toggle_item_contents/enum.EnumStructVariant.html`, and more generated pages.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 185 lines with 34 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
