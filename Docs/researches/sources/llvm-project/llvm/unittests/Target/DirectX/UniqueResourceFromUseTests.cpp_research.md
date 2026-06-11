# Research: sources/llvm-project/llvm/unittests/Target/DirectX/UniqueResourceFromUseTests.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/DirectX/UniqueResourceFromUseTests.cpp`
Purpose: unit-tests `DXILResourceAnalysis` behavior for `llvm.dx.resource.handlefrombinding` users, specifically how repeated `llvm.dx.resource.updatecounter` calls collapse into one `ResourceCounterDirection`. Key symbols are the `UniqueResourceFromUseTest` fixture, `parseAsm`, `DXILResourceMap`, and the five cases covering `Decrement`, `Increment`, `Unknown`, per-resource mixed directions, and `Invalid` on conflicting updates to one handle. Dependencies are LLVM asm parsing, `PassBuilder`, `ModuleAnalysisManager`, `DXILResourceTypeAnalysis`, `DXILResourceAnalysis`, and DirectX intrinsics enums. Integration role: guards DXIL resource metadata derivation from IR use-sites rather than declarations. Risks/study notes: tests assume `F.users()` over the intrinsic function yields only `CallInst`s and rely on `DRM.find(CI)` succeeding; this is a narrow contract test, not a diagnostic-content test.
