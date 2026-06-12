# Research: sources/rust/tests/rustdoc-html/type-alias/impl_trait_in_assoc_type.rs

## Purpose
Rustdoc HTML regression test for `impl_trait_in_assoc_type`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `AlwaysTrue`, type `Item`, type `IntoIter`, fn `into_iter`. Implementation blocks exercise `impl IntoIterator for AlwaysTrue`. Feature gates expose unstable syntax needed by this fixture: `impl_trait_in_assoc_type`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=2. Primary checked output targets include `impl_trait_in_assoc_type/struct.AlwaysTrue.html`, `-`.

## Dependencies
unstable feature gates: impl_trait_in_assoc_type.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation. Exercises type-alias-specific rendering/search paths, including alias targets, reexports, associated types, or layout details where present.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 17 lines with 2 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
