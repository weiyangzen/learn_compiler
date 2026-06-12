# Research: sources/rust/tests/ui/span/lint-unused-unsafe.rs

## Purpose
This UI test captures extern item linkage, diagnostic span precision, where-clause obligations for `lint-unused-unsafe`. The leading source comment states: Exercise the unused_unsafe attribute in some positive and negative cases It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 const, 115 functions, 1 impl, 6 mods, 1 struct, 1 trait. Key names: `mod foo`, `function bar`, `function callback`, `function unsf`, `function bad1`, `function bad2`, `function bad3`, `function bad4`, `function bad5`, `function bad6`, `function bad7`, `function good0`, `function good1`, `function good2`, and 111 more. Important attributes/features: `allow(dead_code)`, `deny(unused_unsafe)`, `allow(unused_unsafe)`, `allow(unused_unsafe)`, `allow(unused_unsafe)`, `deny(unused_unsafe)`, `deny(unsafe_op_in_unsafe_fn)`, `allow(unused_unsafe)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`; 127 additional entries omitted from this summary.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `bar`, `callback`, `unsf`, `bad1`, `bad2`, `bad3`, `bad4`, `bad5`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `allow(dead_code)`, `deny(unused_unsafe)`, `allow(unused_unsafe)`, `allow(unused_unsafe)`, `allow(unused_unsafe)`, `deny(unused_unsafe)`, `deny(unsafe_op_in_unsafe_fn)`, `allow(unused_unsafe)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`, `deny(unsafe_op_in_unsafe_fn)`; 127 additional entries omitted from this summary.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 174 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 174 inline expected-diagnostic marker(s), including `ERROR: unnecessary \`unsafe\` block`, `ERROR: unnecessary \`unsafe\` block`, `ERROR: unnecessary \`unsafe\` block`, `ERROR: unnecessary \`unsafe\` block`, `ERROR: unnecessary \`unsafe\` block`, `ERROR: unnecessary \`unsafe\` block`, ...
