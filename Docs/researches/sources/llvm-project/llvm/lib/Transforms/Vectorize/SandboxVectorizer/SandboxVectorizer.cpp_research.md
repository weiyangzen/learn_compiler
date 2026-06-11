# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.cpp`
- Purpose: top-level LLVM function pass wrapper that builds SandboxIR, chooses a pass pipeline, filters functions, and runs the sandbox vectorizer.
- Important symbols: CLI knobs `sbvec-print-pass-pipeline`, `sbvec-passes`, and regex-based `sbvec-allow-files`; default pipeline is `seed-collection<tr-save,bottom-up-vec,load-store-vec,tr-accept-or-revert>`; `allowFile` parses comma-separated regexes; `runImpl` rejects unsupported targets/functions and clears `Ctx` after each run.
- Dependencies/configuration: depends on LLVM analyses `TTI`, `AA`, `SE`, SandboxIR `Context`, and `SandboxVectorizerPassBuilder`.
- Integration role: integration point with the new pass manager; preserves CFG analyses on change and owns pass-pipeline configuration.
- Risks/study notes: `Ctx` is pass-scoped and explicitly cleared to avoid stale LLVM/SandboxIR mappings; file filtering is for debugging; vectorization is skipped for targets with no vector registers or functions with `NoImplicitFloat`.
