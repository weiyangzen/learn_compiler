# Research: sources/rust/tests/rustdoc-html/trait-item-info.rs

## Purpose
Rustdoc HTML regression test for `trait-item-info`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include trait `Foo`, fn `bla`, fn `bar`. The crate is named `foo` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `staged_api`. Documentation comments or notes provide rendered prose/link input such as: `doc`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=3. Primary checked output targets include `foo/trait.Foo.html`, `-`.

## Dependencies
unstable feature gates: staged_api.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 24 lines with 3 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
