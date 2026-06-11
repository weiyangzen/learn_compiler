# Research: sources/perfetto/include/perfetto/ext/base/http/sha1.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/http/sha1.h`
Purpose: declares SHA-1 helpers for HTTP-related code, likely for WebSocket handshake support. Important symbols: `kSHA1Length`, `SHA1Digest`, and overloads of `SHA1Hash` for `std::string` and raw buffer. Integration role: exposes digest computation without showing implementation here. Risk/study: SHA-1 is acceptable for protocol compatibility but should not be treated as a modern security primitive.
