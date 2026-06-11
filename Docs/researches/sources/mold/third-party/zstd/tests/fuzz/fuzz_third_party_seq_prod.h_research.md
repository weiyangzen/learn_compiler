# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz_third_party_seq_prod.h

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_third_party_seq_prod.h`
- Purpose: extension contract for fuzzing third-party sequence producer plugins inside the existing fuzz harness.
- Key symbols/config: lifecycle APIs `FUZZ_seqProdSetup()`, `FUZZ_seqProdTearDown()`, `FUZZ_createSeqProdState()`, `FUZZ_freeSeqProdState()`, producer callback `FUZZ_thirdPartySeqProd()`, and gating macros `FUZZ_SEQ_PROD_SETUP/TEARDOWN`.
- Dependencies/integration: activated only when `FUZZ_THIRD_PARTY_SEQ_PROD` is defined and when a custom object file is passed into the build.
- Risks/study notes: the shared state object is explicitly single-threaded per testcase; the header notes that this approach may need redesign if fuzzing multithreaded sequence-producer paths later.
