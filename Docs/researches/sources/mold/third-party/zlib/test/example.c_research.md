# Research: sources/mold/third-party/zlib/test/example.c

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/test/example.c`
- Purpose: Small end-to-end sample and smoke test covering memory compression, `gz*` file I/O, streaming `deflate/inflate`, full flush recovery, and preset dictionaries.
- Important symbols/configuration: `CHECK_ERR`, sample payload `hello`, dictionary `"hello"`, and conditional `Z_SOLO` allocation hooks. Test helpers exercise `compress/uncompress`, `gzopen/gzread/gzseek/gzgets`, `deflateParams`, `inflateSync`, `deflateSetDictionary`, and `inflateSetDictionary`.
- Dependencies/integration: Depends only on public `zlib.h` plus libc. It is a consumer-facing usage example and regression smoke test for the public API surface.
- Risks: Error handling is intentionally abrupt (`exit(1)`), buffer sizing is simplistic, and the test assumes local filesystem access for `foo.gz`. It validates API behavior, not robustness under adversarial input.
- Study notes: Good first file for understanding the intended lifecycle of `z_stream` and how zlib expects callers to manage `avail_in/avail_out`, finish loops, and dictionary negotiation.
