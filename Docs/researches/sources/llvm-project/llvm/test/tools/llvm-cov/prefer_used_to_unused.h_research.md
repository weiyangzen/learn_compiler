# Research: sources/llvm-project/llvm/test/tools/llvm-cov/prefer_used_to_unused.h

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/prefer_used_to_unused.h`
- Purpose/role: Ensures `llvm-cov` prefers real coverage mapping for an inline function over earlier dummy mapping emitted for an unused definition.
- Key content: Two inline functions, `sampleFunc` and `simpleFunc`, with line-by-line FileCheck expectations. RUN lines use prebuilt `.covmapping`/`.proftext` and `-path-equivalence`.
- Risks/study notes: Test hinges on function hash semantics noted in comments: `sampleFunc`’s used instance has non-zero hash, while `simpleFunc` may have zero either way. Good for duplicate-function-record selection behavior.
