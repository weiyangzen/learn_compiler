# Research: sources/perfetto/src/base/http/sha1.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/http/sha1.cc`
- Purpose: standalone SHA-1 implementation used by HTTP/WebSocket code.
- Important symbols: internal `SecureHashAlgorithm`, helpers `BSwap32`, `f`, `S`, `K`, exported overloads `SHA1Hash(const void*, size_t)` and `SHA1Hash(const std::string&)`.
- Dependencies: only standard headers plus public `sha1.h`; no external crypto library.
- Integration role: computes WebSocket handshake digest from `Sec-WebSocket-Key + GUID`.
- Risks: shared mutable state is only per-instance, so thread-safe if callers use separate objects; implementation is SHA-1 by design, acceptable here for protocol compatibility but not for modern security use.
- Study notes: `Final()` byte-swaps digest words to network order; `Update()` tracks bit length in `l`; padding follows FIPS 180-3.
