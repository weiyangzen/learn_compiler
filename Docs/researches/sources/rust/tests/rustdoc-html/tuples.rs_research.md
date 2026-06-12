# Research: sources/rust/tests/rustdoc-html/tuples.rs

## Purpose
Rustdoc HTML regression test for `tuples`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include fn `tuple0`, fn `tuple1`, fn `tuple2`, fn `tuple1_t`, fn `tuple2_t`, fn `tuple2_tu`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=6, `snapshot`=6. Primary checked output targets include `foo/fn.tuple0.html`, `foo/fn.tuple1.html`, `foo/fn.tuple2.html`, `foo/fn.tuple1_t.html`, `foo/fn.tuple2_t.html`, `foo/fn.tuple2_tu.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 20 lines with 12 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
