# Research: sources/llvm-project/llvm/unittests/Support/SipHashTest.cpp

Source group: `group-007260-32ae7a2e07aa`
Grouped report: `Docs/researches/groups/group-007260-32ae7a2e07aa_research.md`

## `sources/llvm-project/llvm/unittests/Support/SipHashTest.cpp`
- Purpose: validates LLVM’s SipHash implementations against reference test vectors and checks stable wrapper APIs used by LLVM/ABI consumers.
- Important symbols/config: `getSipHash_2_4_64`, `getSipHash_2_4_128`, `getStableSipHash`, `getPointerAuthStableSipHash`; large embedded `ExpectedSipHash64/128` tables are lifted from the reference implementation.
- Dependencies: `llvm/Support/SipHash.h`, `ArrayRef`, gtest.
- Integration role: anchors both generic SipHash correctness and LLVM-specific “stable” hashes, including a 16-bit pointer-auth flavored variant with ABI-significant outputs.
- Risks: wrapper tests hard-code ABI-visible values, so any seed/algorithm change is intentionally breaking. The pointer-auth tests include edge cases that explicitly differ from naive truncation.
- Study notes: the stable-hash string literals are the high-signal part if you are tracking compatibility promises rather than the full cryptographic primitive.
