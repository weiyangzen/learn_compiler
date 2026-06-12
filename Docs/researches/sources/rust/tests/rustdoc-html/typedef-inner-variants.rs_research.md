# Research: sources/rust/tests/rustdoc-html/typedef-inner-variants.rs

## Purpose
Rustdoc HTML regression test for `typedef-inner-variants`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Adt`, struct `Ty`, struct `TyCtxt`, struct `One`, struct `OnceA`, struct `HighlyGenericStruct`, enum `IrTyKind`, trait `Interner`, union `OneOr`, type `Adt`, type `Ty`, type `AliasTy`, type `NearlyTyKind`, type `TyKind`, and additional declarations. Implementation blocks exercise `impl Interner for TyCtxt`. The crate is named `inner_variants` for deterministic output paths. Documentation comments or notes provide rendered prose/link input such as: `Doc comment for AdtKind`; `and another one for TyKind`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:cross_crate_generic_typedef.rs`=1, `count`=30, `has`=18, `matches`=8. Primary checked output targets include `inner_variants/type.AliasTy.html`, `-`, `inner_variants/enum.IrTyKind.html`, `inner_variants/type.NearlyTyKind.html`, `inner_variants/type.TyKind.html`, `inner_variants/union.OneOr.html`, `inner_variants/type.OneOrF64.html`, `inner_variants/struct.One.html`, and more generated pages.

## Dependencies
source-level imports/reexports: extern crate cross_crate_generic_typedef; pub use cross_crate_generic_typedef::InlineU64; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 126 lines with 57 rustdoc directives. Expected output paths are rooted at crate `inner_variants` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
