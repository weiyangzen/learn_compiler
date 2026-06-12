# Research: sources/rust/tests/rustdoc-html/constant/assoc-const-has-projection-ty.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-const-has-projection-ty`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/assoc-const-has-projection-ty.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 31 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `type Ty`
- `const CT`
- `struct Struct`
- `impl Trait for Struct`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "it"]`
- test directive `// Crucially, when constructing the MIR const we passed the unnormalized type of the initializer,`
- test directive `// i.e., the projection \`<Struct as Trait>::Ty\` instead of the normalized \`u32\` which the`
- test directive `//@ has it/struct.Struct.html`
- test directive `//@ has - '//*[@id="associatedconstant.CT"]' 'const CT: Self::Ty = 1'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `// Crucially, when constructing the MIR const we passed the unnormalized type of the initializer,`
- directive `// i.e., the projection \`<Struct as Trait>::Ty\` instead of the normalized \`u32\` which the`
- directive `//@ has it/struct.Struct.html`
- directive `//@ has - '//*[@id="associatedconstant.CT"]' 'const CT: Self::Ty = 1'`
