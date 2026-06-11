# Research: sources/systemtap/bpf-bitset.cxx

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-bitset.cxx`
- Implements the runtime-sized bitset utilities declared in `bpf-bitset.h`, including 1-D queries and 2-D storage ownership.
- Important symbols:
  - `throw_out_of_range`.
  - `bitset::set1_const_ref::{empty, operator==, is_subset_of, find_first, find_next, find_next_zero}`.
  - `set1` and `set2` constructors/destructors.
  - `operator<<` for textual set printing.
- Dependencies: only the local header and standard library/compiler builtins (`__builtin_ctzl`).
- Integration role: these bitsets back dataflow-heavy BPF optimizer logic such as liveness sets and interference graphs.
- Risks:
  - `find_*` relies on `__builtin_ctzl`; portability assumptions are GNU/Clang-centric.
  - `set1_const_ref` is a non-owning view over mutable `word_t*`; lifetime correctness depends on callers.
  - Equality/subset operations require matching word widths and silently encode bitset size via storage shape, not explicit bit count.
- Study notes: the key distinction is between views (`set1_const_ref`, `set1_ref`) and owning containers (`set1`, `set2`).
