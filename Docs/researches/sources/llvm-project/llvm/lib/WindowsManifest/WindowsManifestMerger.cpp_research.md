# Research: sources/llvm-project/llvm/lib/WindowsManifest/WindowsManifestMerger.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/WindowsManifest/WindowsManifestMerger.cpp`
- Purpose: implements Windows manifest XML merging behind `WindowsManifestMerger`, with a libxml2-backed `WindowsManifestMergerImpl` and a `WindowsManifestError` error type.
- Key symbols/config: merge logic is driven by `MtNsHrefsPrefixes`, `namespaceOverrides`, `mergeAttributes`, `mergeNamespaces`, `treeMerge`, and post-pass cleanup via `checkAndStripPrefixes`; build behavior is split by `#if LLVM_ENABLE_LIBXML2`.
- Dependencies/integration: uses LLVM `Error`, `MemoryBuffer`, `Twine`, and libxml2 DOM APIs; integrated as a reusable manifest combiner for Windows tooling.
- Risks/study notes: code is namespace-heavy and mutates libxml nodes in place, so correctness depends on subtle default/prefixed namespace precedence rules; parse errors are reduced to a single boolean, so diagnostics are intentionally coarse.
