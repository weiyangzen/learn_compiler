# Research: sources/perfetto/ui/src/base/string_utils_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/string_utils_unittest.ts`
Purpose: verifies base64, UTF-8, arbitrary-binary encoding, SQL escaping, text cropping, and line splitting. Important coverage: non-ASCII UTF-8 roundtrips, invalid-UTF8-safe binary transport, apostrophe escaping, and emoji-safe truncation. Study note: no direct tests cover `sqlNameSafe` or chat-app replacement normalization.
