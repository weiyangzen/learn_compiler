# Research: sources/llvm-project/llvm/unittests/XRay/FDRBlockVerifierTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/FDRBlockVerifierTest.cpp`
- Purpose: validates `BlockVerifier` over indexed or standalone FDR blocks.
- Coverage/integration: includes valid v3 blocks, tolerated omissions (`PIDRecord`, `BufferExtents`), ignoring records after `EndBufferRecord`, and rejecting malformed version-2-style record sequences; it uses `llvm/Testing/Support/Error.h` matchers for success/failure paths.
- Risks/study notes: the “missing” tests show verifier semantics are permissive in some cases, so this file is important for understanding what the verifier treats as malformed versus merely incomplete.
