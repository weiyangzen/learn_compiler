# Research: sources/llvm-project/llvm/unittests/TargetParser/RISCVISAInfoTest.cpp

Source group: `group-007266-8f08c51c0fdd`
Grouped report: `Docs/researches/groups/group-007266-8f08c51c0fdd_research.md`

## `sources/llvm-project/llvm/unittests/TargetParser/RISCVISAInfoTest.cpp`
- Purpose: exhaustive unit coverage for `llvm::RISCVISAInfo` parsing, normalization, feature emission, extension ordering, and help/diagnostic printing. This is effectively a specification-by-tests for accepted `-march` syntax and implied/forbidden RISC-V extension combinations.
- Important symbols:
  - Local `operator==` for `RISCVISAUtils::ExtensionVersion` enables direct version comparisons in assertions.
  - Main APIs under test: `parseNormalizedArchString`, `parseArchString`, `toString`, `getExtensions`, `getXLen`, `getFLen`, `getMinVLen`, `getMaxELen`, `getMaxELenFp`, `toFeatures`, `isSupportedExtensionWithVersion`, `getTargetFeatureForExtension`, `printSupportedExtensions`, `printEnabledExtensions`.
  - `RISCVISAUtils::OrderedExtensionMap` ordering is validated explicitly.
- Dependencies/configuration:
  - Uses LLVM error plumbing via `takeError()` and `toString(...)`.
  - Uses LLVM test helper `ASSERT_THAT_EXPECTED(..., Succeeded())`.
  - Uses GoogleTest/GoogleMock matchers like `ElementsAre`, `EndsWith`, `HasSubstr`.
  - Output-printing tests depend on `outs()` flushing and `testing::internal::CaptureStdout()`.
- Integration role:
  - Guards front-end/backend agreement for RISC-V ISA strings, especially expansion of shorthand (`g`, `gcv`, profiles), implication rules, experimental-extension gating, and conversion into LLVM target features.
  - The huge golden help-text test also locks the public extension/profile inventory and formatting.
- Risks:
  - Very brittle to intentional spec churn: extension versions, experimental status, profile membership, output formatting, and ordering changes will require synchronized test updates.
  - Some tests document current behavior rather than normative intent; comments admit this for duplicate profile extensions and experimental transitions.
  - The long captured-output literal is high-maintenance and can fail on benign formatting/list-order changes.
- Study notes:
  - Strong coverage exists for malformed syntax classes: bad base ISA, separators, duplicate extensions, version syntax, unsupported names/versions.
  - Implied-extension logic is a major focus: `g`, `v`, crypto groups, `zce`, `zca`, `zcmp`, `zcmt`, vector minimum lengths, and conflict/dependency diagnostics.
  - Normalized parsing is intentionally more permissive for unknown multi-letter extensions than standard `parseArchString`, which defaults to rejecting unknowns.
