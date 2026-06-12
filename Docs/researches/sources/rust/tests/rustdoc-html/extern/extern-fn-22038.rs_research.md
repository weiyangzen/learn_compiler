# Research: sources/rust/tests/rustdoc-html/extern/extern-fn-22038.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-fn-22038.rs` is a small Rust crate or auxiliary crate named by `extern-fn-22038` with 23 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/22038 / '//pre[@class="rust item-decl"]' 'pub unsafe extern "C" fn foo1()' / '//pre[@class="rust item-decl"]' 'pub unsafe extern "system" fn foo2()' / '//pre[@class="rust item-decl"]' 'pub extern "C" fn bar()' / '//pre[@class="rust item-decl"]' 'pub extern "system" fn baz()'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_22038"]`.
Public surface under test: `function foo1`, `function foo2`, `extern function foo1`, `extern function foo2`, `extern function bar`, `extern function baz`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has issue_22038/fn.foo1.html \`; `//@ has issue_22038/fn.foo2.html \`; `//@ has issue_22038/fn.bar.html \`; `//@ has issue_22038/fn.baz.html \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `issue_22038/fn.foo1.html`, `issue_22038/fn.foo2.html`, `issue_22038/fn.bar.html`, `issue_22038/fn.baz.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
