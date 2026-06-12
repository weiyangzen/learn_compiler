# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-sanity.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-attribute-sanity`. The leading source comment states: Various checks that stability attributes are used correctly, per RFC 507 It is primarily an expected-diagnostic test with inline error, note annotations.

## Important APIs/Data Structures
Declared Rust items include 1 const, 18 functions, 3 mods. Key names: `mod bogus_attribute_types_1`, `function f1`, `function f2`, `function f3`, `function f5`, `function f6`, `mod missing_feature_names`, `function f1`, `function f2`, `function f3`, `mod missing_version`, `function f1`, `function f2`, `function f3`, and 8 more. Important attributes/features: `feature(staged_api)`, `stable(feature = "rust1", since = "1.0.0")`, `stable(feature = "a", since = "4.4.4", reason)`, `stable(feature = "a", since)`, `stable(feature, since = "3.3.3")`, `stable(feature = "a", since(b))`, `stable(feature(b), since = "3.3.3")`, `unstable(issue = "none")`, `unstable(feature = "b")`, `stable(since = "3.3.3")`, `stable(feature = "a")`, `stable(feature = "a", since = "4.4.4")`; 11 additional entries omitted from this summary.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f1`, `f2`, `f3`, `f5`, `f6`, `f1`, `f2`, `f3`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 20 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 20 inline expected-diagnostic marker(s), including `ERROR malformed \`stable\` attribute input [E0539]`, `ERROR malformed \`stable\` attribute input [E0539]`, `ERROR malformed \`stable\` attribute input [E0539]`, `ERROR malformed \`stable\` attribute input [E0539]`, `ERROR malformed \`stable\` attribute input [E0539]`, `ERROR missing 'feature' [E0546]`, ... Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
