# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Frontend/OpenACC/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Frontend/OpenACC/BUILD.gn`
Purpose: defines `LLVMFrontendOpenACC`. Key symbols/config: single `ACC.cpp` plus `public_deps` on generated OpenACC tables `acc_gen`. Dependencies: `Frontend/Directive`, `Support`. Integration: OpenACC frontend support wired to generated directive metadata. Risks/study: build correctness depends on generated tables being kept aligned with source includes.
