# Research: sources/rust/tests/rustdoc-html/where.rs

## Purpose
Rustdoc HTML regression test for `where`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Alpha`, struct `Delta`, struct `Echo`, struct `Simd`, enum `Foxtrot`, trait `MyTrait`, trait `Bravo`, trait `TraitWhere`, type `Item`, type `Golf`, fn `charlie`, fn `delta`, fn `func`, fn `lines`, and additional declarations. Implementation blocks exercise `impl Delta<D> where D: MyTrait`, `impl MyTrait for Echo<E>where E: MyTrait`, `impl MyTrait for Foxtrot<F>where F: MyTrait`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=11, `snapshot`=7. Primary checked output targets include `foo/struct.Alpha.html`, `foo/trait.Bravo.html`, `foo/fn.charlie.html`, `foo/struct.Delta.html`, `foo/struct.Simd.html`, `foo/trait.TraitWhere.html`, `foo/struct.Echo.html`, `foo/trait.MyTrait.html`, and more generated pages.

## Dependencies
source-level imports/reexports: use std::io::Lines.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 73 lines with 18 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
