# Research: sources/rust/tests/rustdoc-js/auxiliary/merged-dep.rs

## Purpose
Rust source fixture for rustdoc search behavior in `merged-dep.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Dep`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `doc-flags:--merge=none`=1, `doc-flags:--parts-out-dir=info/doc.parts/merged-dep`=1, `doc-flags:-Zunstable-options`=1, `unique-doc-out-dir`=1.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data. Acts as an auxiliary crate dependency for another listed rustdoc test rather than a standalone top-level assertion file.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 6 lines with 4 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
