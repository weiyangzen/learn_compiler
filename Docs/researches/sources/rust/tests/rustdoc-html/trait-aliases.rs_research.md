# Research: sources/rust/tests/rustdoc-html/trait-aliases.rs

## Purpose
Rustdoc HTML regression test for `trait-aliases`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include trait `Alias0`, trait `Alias1`, trait `Alias2`, trait `Alias3`, trait `Alias4`, fn `usage0`, fn `usage1`, mod `link0`. The crate is named `it` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `trait_alias`. Documentation comments or notes provide rendered prose/link input such as: `[Alias0], [type@Alias1]`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:`=1, `has`=34. Primary checked output targets include `it/all.html`, `it/index.html`, `it/traitalias.Alias0.html`, `-`, `it/traitalias.Alias1.html`, `it/traitalias.Alias2.html`, `it/traitalias.Alias3.html`, `it/traitalias.Alias4.html`, and more generated pages.

## Dependencies
source-level imports/reexports: extern crate ext_trait_aliases as ext; pub use ext::ExtAlias0; pub use ext::ExtAlias1; pub use ext::ExtAlias2; pub use ext::ExtAlias3; pub use ext::ExtAlias4; unstable feature gates: trait_alias; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 82 lines with 35 rustdoc directives. Expected output paths are rooted at crate `it` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
