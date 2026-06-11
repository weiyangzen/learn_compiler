# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-isel-fuzzer/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-isel-fuzzer/BUILD.gn`
Purpose: builds the `llvm-isel-fuzzer` fuzzer target. Key symbols: `fuzzer(...)` rule, dummy main `DummyISelFuzzer.cpp`, main source `llvm-isel-fuzzer.cpp`. Dependencies: analysis/bitcode/codegen/asmprinter/selectiondag/fuzzmutate/IR/IRReader/MC/Support/Target stack plus Scalar transforms. Integration: fuzzes instruction selection/codegen paths. Risks/study: broad target/codegen deps mean corpus minimization and verifier checks are important.
