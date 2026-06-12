# Research: sources/rust/tests/rustdoc-html/type-alias/cross-crate-115718.rs

## Purpose
Rustdoc HTML regression test for `cross-crate-115718`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include trait `MyTrait2`, trait `MyTrait3`, type `MyType`, fn `method_trait_2`, fn `method_trait_3`. Implementation blocks exercise `impl MyTrait2 for MyStruct<u16>`, `impl MyTrait3 for MyType`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!hasraw`=3, `aux-build:`=1, `hasraw`=3. Primary checked output targets include `type.impl/parent_crate_115718/struct.MyStruct.js`, `foo/type.MyType.html`.

## Dependencies
source-level imports/reexports: extern crate parent_crate_115718; use parent_crate_115718::MyStruct; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation. Exercises type-alias-specific rendering/search paths, including alias targets, reexports, associated types, or layout details where present.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 34 lines with 7 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
