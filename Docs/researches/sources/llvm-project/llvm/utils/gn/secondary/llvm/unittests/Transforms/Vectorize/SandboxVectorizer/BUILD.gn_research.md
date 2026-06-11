# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/BUILD.gn`
Defines `SandboxVectorizerTests` with analysis, asm parser, IR, `SandboxIR`, `TargetParser`, and vectorize transforms. Role is dedicated sandbox-vectorizer testing across legality, scheduling, regions, and utils. Risk/study: cross-subsystem coupling to `SandboxIR` is explicit.
