# Research: sources/perfetto/src/trace_processor/core/util/sort.h

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/core/util/sort.h`
- Purpose: header-only sorting utilities for trace-processor internals, with two distinct algorithms: stable LSD radix sort for fixed-width unsigned/big-endian keys and non-stable MSD radix sort for variable-length string keys.
- Important symbols: `internal::GetRadix`, `internal::CountingSortPass`, `RadixSort`, and `MsdRadixSort`. `RadixSort` requires `T` to be trivially copyable, external scratch storage, and a reusable `counts` buffer sized for `1 << 16`.
- Dependencies/config: relies on `perfetto/ext/base/endian.h`; 16-bit radix extraction explicitly converts from big-endian to host order, so callers must supply keys in big-endian byte order for multi-byte numeric correctness.
- Integration role: low-level performance primitive intended to avoid generic comparator costs in hot paths; MSD variant is iterative via `WorkItem` stack to avoid recursive depth issues.
- Risks: `RadixSort` contract is easy to misuse because tests show native-endian 32-bit smoke coverage but comments state big-endian input is required; wrong key byte order silently mis-sorts. `MsdRadixSort` copies subranges into scratch on each partition and falls back to `std::sort` at size `<= 24`, so small-bucket behavior is comparator-based and explicitly unstable.
- Study notes: LSD path does “ping-pong” between `begin` and `scratch_begin`; caller must use returned pointer. MSD bucket `0` is “string ended before current depth”, which preserves prefix ordering like `"ban" < "banana"`.
