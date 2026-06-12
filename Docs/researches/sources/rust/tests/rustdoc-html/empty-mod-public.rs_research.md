# Research: sources/rust/tests/rustdoc-html/empty-mod-public.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/empty-mod-public.rs` is a small Rust crate or auxiliary crate named by `empty-mod-public` with 18 source lines and 12 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `module foo`, `module bar`, `module baz`.
Rustdoc-test directives: has=3, hasraw=3, matches=6.
Representative checks: `//@ has 'empty_mod_public/index.html' '//a[@href="foo/index.html"]' 'foo'`; `//@ hasraw 'empty_mod_public/sidebar-items.js' 'foo'`; `//@ matches 'empty_mod_public/foo/index.html' '//h1' 'Module foo'`; `//@ matches - '//*[@class="rustdoc-breadcrumbs"]' 'empty_mod_public'`; `//@ has 'empty_mod_public/index.html' '//a[@href="bar/index.html"]' 'bar'`; `//@ hasraw 'empty_mod_public/sidebar-items.js' 'bar'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 3, `hasraw` 3, `matches` 6.
Observed generated pages include: `empty_mod_public/index.html`, `foo/index.html`, `empty_mod_public/foo/index.html`, `bar/index.html`, `empty_mod_public/bar/index.html`, `baz/index.html`, `empty_mod_public/bar/baz/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
