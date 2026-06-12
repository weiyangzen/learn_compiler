# Research: sources/rust/tests/rustdoc-html/intra-doc/crate-relative-assoc.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/crate-relative-assoc.rs` is a small Rust crate or auxiliary crate named by `crate-relative-assoc` with 18 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: [`crate::TcpStream::read`].

## Important APIs/Data Structures

Public surface under test: `struct TcpStream`, `trait Read`, `module io`, `module bufreader`.
Implementation blocks under test: `impl crate::io::Read for TcpStream`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has crate_relative_assoc/bufreader/index.html '//a/@href' 'struct.TcpStream.html#method.read'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use crate::io::Read`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 1.
Observed generated pages include: `crate_relative_assoc/bufreader/index.html`, `struct.TcpStream.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
