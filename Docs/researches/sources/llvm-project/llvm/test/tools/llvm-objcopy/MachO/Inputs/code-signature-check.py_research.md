# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/code-signature-check.py

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/code-signature-check.py`
- Purpose: Standalone Mach-O code-signature validator used by tests around `LC_CODE_SIGNATURE` preservation. It parses superblob/code-directory structures, prints them, extracts the identifier string, then recomputes per-page SHA-256 hashes over the signed code range and exits nonzero on mismatch.
- Dependencies/integration/risk/study notes: Important symbols are `CodeDirectoryVersion`, `CodeDirectory.make`, versioned `NamedTuple` layouts, `CodeDirectorySuperBlob.make`, and `unpack_null_terminated_string`; all parsing is big-endian via `struct.unpack_from(">...")`. Risk is narrow format coverage: hash algorithm is hardcoded to SHA-256, magic values are not validated beyond dispatching on version, and malformed offsets/counts are trusted, but that is acceptable for controlled test fixtures.
