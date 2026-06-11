# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/CMakeLists.txt

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/CMakeLists.txt`
Purpose: declares the `LLVMVectorize` component library and its source/layout dependencies.

Important symbols/configuration:
- `add_llvm_component_library(LLVMVectorize ...)` lists vectorization sources, including classic passes (`LoopVectorize.cpp`, `SLPVectorizer.cpp`, `LoadStoreVectorizer.cpp`) and the `SandboxVectorizer/*` subtree.
- `ADDITIONAL_HEADER_DIRS` points at `llvm/Transforms`, `llvm/Transforms/Vectorize`, and `.../SandboxVectorizer`.
- `DEPENDS intrinsics_gen` means generated intrinsic headers/tables are required before building this component.
- `LINK_COMPONENTS` pulls in `Analysis`, `Core`, `Support`, `TransformUtils`, and `SandboxIR`.

Dependencies:
- Build-system level dependency on LLVM component library infrastructure and generated intrinsics.

Integration role:
- Build manifest tying vectorization implementations into one linkable LLVM component.

Risks:
- Library membership is explicit; adding/removing vectorizer source files requires updating this list.
- `SandboxVectorizer` code is first-class in the component build, not optional in this manifest.

Study notes:
- Useful for scoping what belongs to the vectorization library and what it links against.
