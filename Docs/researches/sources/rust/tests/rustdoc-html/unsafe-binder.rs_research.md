# Research: sources/rust/tests/rustdoc-html/unsafe-binder.rs

## Purpose
Rustdoc HTML regression test for `unsafe-binder`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include fn `meow`, fn `meow_squared`. Feature gates expose unstable syntax needed by this fixture: `unsafe_binders`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:unsafe-binder-dep.rs`=1, `has`=3. Primary checked output targets include `unsafe_binder/fn.woof.html`, `unsafe_binder/fn.meow.html`, `unsafe_binder/fn.meow_squared.html`.

## Dependencies
source-level imports/reexports: extern crate unsafe_binder_dep; pub use unsafe_binder_dep::woof; unstable feature gates: unsafe_binders; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 15 lines with 4 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
