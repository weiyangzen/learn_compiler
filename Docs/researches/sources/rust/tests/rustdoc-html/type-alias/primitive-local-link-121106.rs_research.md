# Research: sources/rust/tests/rustdoc-html/type-alias/primitive-local-link-121106.rs

## Purpose
Rustdoc HTML regression test for `primitive-local-link-121106`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Node`, type `Alias`, fn `edge`, mod `i32`. Implementation blocks exercise `impl Node`. The crate is named `foo` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `rustc_attrs`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=1, `has`=3, `hasraw`=1. Primary checked output targets include `foo/primitive.i32.html`, `foo/index.html`, `foo/struct.Node.html`, `foo/type.Alias.html`, `type.impl/foo/struct.Node.js`.

## Dependencies
unstable feature gates: rustc_attrs.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation. Exercises type-alias-specific rendering/search paths, including alias targets, reexports, associated types, or layout details where present.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 19 lines with 5 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
