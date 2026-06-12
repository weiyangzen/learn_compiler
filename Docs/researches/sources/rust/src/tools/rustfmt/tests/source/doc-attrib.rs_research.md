# Research: sources/rust/src/tools/rustfmt/tests/source/doc-attrib.rs

## Purpose
Documentation/frontmatter formatting fixture covering doc comments, doc attributes, examples, and markdown-like headers.

## Important APIs/Data Structures
Declared Rust items: `struct A`, `struct B`, `mod tests`, `impl A`, `fn f`, `fn g`, `struct C`, `fn foo`, `mod issue_2620`, `struct Params`, `type Os`, `struct ContradictAccessors`, `struct mbedtls_mpi`. Rustfmt option markers: `wrap_comments: true`, `normalize_doc_attributes: true`. Conditional forms present: `#[cfg(feature = "this_line_is_101_characters_long_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")]`, `#[cfg(not(all(feature="std",               any(target_os = "linux", target_os = "android",                   target_os = "netbsd",                   target_os = "dragonfly",                   target_os = "haiku",                   target_os = "emscripten",                   target_os = "solaris",                   target_os = "cloudabi",                   target_os = "macos", target_os = "ios",                   target_os = "freebsd",                   target_os = "openbsd",                   target_os = "redox",                   target_os = "fuchsia",                   windows,                   all(target_arch = "wasm32", feature = "stdweb"),                   all(target_arch = "wasm32", feature = "wasm-bindgen"),               ))))]`. Fixture metrics: 118 lines, 29 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `f`, `g`, `foo`; conditional or loop syntax exercises block layout.

## Dependencies
conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `doc-attrib.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `wrap_comments: true`, `normalize_doc_attributes: true`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
