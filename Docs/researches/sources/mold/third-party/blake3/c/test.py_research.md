# Research: sources/mold/third-party/blake3/c/test.py

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/test.py`
- Purpose: Python oracle runner that checks the compiled `blake3` test executable against JSON test vectors.
- Important symbols: `run_blake3`, `make_test_input`, `TEST_VECTORS_PATH`. It validates default and XOF output for regular hash, keyed hash, and derive-key modes.
- Dependencies: `test_vectors/test_vectors.json`, local `blake3` executable, and Python stdlib `json`, `subprocess`, `binascii`.
- Integration role: end-to-end correctness check for the compiled C test harness.
- Risks: `hexlify(TEST_VECTORS["key"].encode())` assumes the JSON key is a text string whose UTF-8 bytes are the actual key material; that matches visible usage but is subtle. The script relies on `assert`, so running Python with optimizations would disable checks.
- Study notes: the repeating-byte input pattern with period 251 is designed to catch block reordering bugs in SIMD/tree implementations.
