# Research: sources/rust/tests/rustdoc-html/titles.rs

## Purpose
Rustdoc HTML regression test for `titles`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `__Thing`, struct `FooStruct`, enum `FooEnum`, trait `FooTrait`, type `FooType`, fn `foo_ffn`, fn `foo_fn`, mod `foo_mod`, mod `bool`, const `FOO_CONSTANT`, static `FOO_STATIC`, static `FOO_FSTATIC`. The crate is named `foo` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `rustc_attrs`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `count`=2, `matches`=30. Primary checked output targets include `foo/index.html`, `foo/foo_mod/index.html`, `-`, `foo/fn.foo_ffn.html`, `foo/fn.foo_fn.html`, `foo/trait.FooTrait.html`, `foo/struct.FooStruct.html`, `foo/enum.FooEnum.html`, and more generated pages.

## Dependencies
unstable feature gates: rustc_attrs.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 69 lines with 32 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
