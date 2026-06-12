# Research: sources/rust/tests/rustdoc-html/visibility.rs

## Purpose
Rustdoc HTML regression test for `visibility`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `FooPublic`, struct `FooJustCrate`, struct `FooPubCrate`, struct `FooSelf`, struct `FooInSelf`, struct `FooPriv`, struct `FooASuper`, struct `FooAInSuper`, struct `FooAInA`, struct `FooAPriv`, struct `FooBSuper`, struct `FooBInSuperSuper`, struct `FooBInAB`, struct `FooBPriv`, and additional declarations. Implementation blocks exercise `impl PubTrait for FooPublic`, `impl Assoc`. The crate is named `foo` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `inherent_associated_types`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=14, `compile-flags:`=1, `has`=46. Primary checked output targets include `foo/index.html`, `foo/struct.FooPublic.html`, `foo/struct.FooJustCrate.html`, `foo/struct.FooPubCrate.html`, `foo/struct.FooSelf.html`, `foo/struct.FooInSelf.html`, `foo/struct.FooPriv.html`, `foo/a/index.html`, and more generated pages.

## Dependencies
unstable feature gates: inherent_associated_types.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent. Contains non-ASCII text, making encoding and normalization part of the regression surface.

## Test/Build Signals
Source is 130 lines with 61 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
