# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-crypto.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-crypto.s`
Purpose: checks the higher-level `crypto` extension, including its implied AES/SHA2 features and `nocrypto` teardown. Important symbols are `vmull.p64`, AES ops, and SHA1/SHA256 ops; integration is composite-feature toggling and v7/v8 legality diagnostics; risk is heavy dependence on exact error-note sequences.
