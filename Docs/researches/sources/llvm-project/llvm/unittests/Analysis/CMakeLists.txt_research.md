# Research: sources/llvm-project/llvm/unittests/Analysis/CMakeLists.txt

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/CMakeLists.txt`
Purpose: build definition for LLVM `AnalysisTests` unit test target.

- Important configuration: `LLVM_LINK_COMPONENTS` pulls in `Analysis`, `AsmParser`, `CodeGen`, `Core`, `Instrumentation`, `Passes`, `Plugins`, `Support`, `TargetParser`, `TransformUtils`, `IPO`.
- `ANALYSIS_TEST_SOURCES` enumerates all analysis test translation units, including `CGSCCPassManagerTest.cpp`, `IR2VecTest.cpp`, `DXILResourceTest.cpp`, etc.; this file controls manifest-level inclusion order for the test binary.
- Conditional dependency: `MLGO_TESTS TFUtilsTest.cpp` is compiled only when `LLVM_HAVE_TFLITE`; otherwise added to `LLVM_OPTIONAL_SOURCES`.
- Integration role: `add_llvm_unittest_with_input_files(AnalysisTests ...)` creates the gtest executable, adds `intrinsics_gen` dependency, and links `LLVMTestingSupport`; plugin subdirectories `InlineAdvisorPlugin` and `InlineOrderPlugin` are included afterward.
- Platform risk: AIX-specific linker flag `-Wl,-brtl` is injected for runtime plugin symbol binding; failures on AIX plugin tests likely trace here.
