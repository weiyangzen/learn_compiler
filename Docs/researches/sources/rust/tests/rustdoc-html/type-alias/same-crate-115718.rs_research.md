# Research: sources/rust/tests/rustdoc-html/type-alias/same-crate-115718.rs

## Purpose
Rustdoc HTML regression test for `same-crate-115718`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `MyStruct`, trait `MyTrait1`, trait `MyTrait2`, type `MyType`, fn `method_trait_1`, fn `method_trait_2`, fn `method_u32`, fn `method_u16`. Implementation blocks exercise `impl MyStruct<u32>`, `impl MyStruct<u16>`, `impl MyTrait1 for MyStruct<u32>`, `impl MyTrait2 for MyStruct<u16>`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!hasraw`=2, `hasraw`=2. Primary checked output targets include `type.impl/foo/struct.MyStruct.js`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation. Exercises type-alias-specific rendering/search paths, including alias targets, reexports, associated types, or layout details where present.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 34 lines with 4 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
