# Research: sources/rust/tests/rustdoc-html/typedef.rs

## Purpose
Rustdoc HTML regression test for `typedef`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `MyStruct`, trait `MyTrait`, type `MyAlias`, fn `method_on_mytrait`, fn `method_on_mystruct`, fn `method_on_myalias`. Implementation blocks exercise `impl MyStruct`, `impl MyAlias`, `impl MyTrait for MyAlias`. Documentation comments or notes provide rendered prose/link input such as: `Alias docstring`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=6, `hasraw`=1. Primary checked output targets include `typedef/type.MyAlias.html`, `-`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 25 lines with 7 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
