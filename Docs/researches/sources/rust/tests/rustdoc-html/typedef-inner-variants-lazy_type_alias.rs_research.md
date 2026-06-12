# Research: sources/rust/tests/rustdoc-html/typedef-inner-variants-lazy_type_alias.rs

## Purpose
Rustdoc HTML regression test for `typedef-inner-variants-lazy_type_alias`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Pair`, type `ReversedTypesPair`, type `ReadWrite`, type `VecPair`. The crate is named `inner_types_lazy` for deterministic output paths. Feature gates expose unstable syntax needed by this fixture: `lazy_type_alias`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `count`=12, `has`=4. Primary checked output targets include `inner_types_lazy/struct.Pair.html`, `inner_types_lazy/type.ReversedTypesPair.html`, `-`, `inner_types_lazy/type.ReadWrite.html`, `inner_types_lazy/type.VecPair.html`.

## Dependencies
unstable feature gates: lazy_type_alias.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 34 lines with 16 rustdoc directives. Expected output paths are rooted at crate `inner_types_lazy` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
