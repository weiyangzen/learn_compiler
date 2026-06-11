# Research: sources/systemtap/bpf-opt.cxx

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-opt.cxx`
- Implements the BPF optimization/finalization pipeline: lowering string literals, repairing operand forms, CFG cleanup, register allocation, spilling, and final instruction numbering.
- Important symbols/passes:
  - String handling: `alloc_literal_str`, `lower_str_values`.
  - Operand normalization: `fixup_operands`.
  - CFG simplification: `thread_jumps`, `fold_jumps`, `reorder_blocks`.
  - Allocation machinery: `interference_graph`, `copy_graph`, `life_data`, `find_lifetimes`, `find_igraph`, `merge_copies`, `merge`, `allocate`, `spill`, `finalize_allocation`, `reg_alloc`.
  - Verifier-oriented stack initialization: `zero_stack`, `zero_spilled`.
  - Entry point: `program::generate()`.
- Dependencies:
  - Local IR/bitsets from `bpf-internal.h` and `bpf-bitset.h`.
  - `emit_simple_literal_str(...)` declared in `bpf-internal.h`.
- Integration role: this is the pass that turns the looser translator IR (`TMPREG`, string operands, arbitrary block order) into verifier-friendly eBPF-ready IR.
- Risks:
  - `fixup_operands()` rewrites any instruction with a non-32-bit immediate `src1` to `BPF_STX | BPF_MEM | BPF_W` after materializing the constant in a register; the comment matches store-immediate repair, but the condition is generic, so this is a high-risk area to inspect.
  - String lowering consumes stack space aggressively and uses heuristic padding/placement workarounds for verifier behavior.
  - Spilling is whole-program rewriting and can recursively create more temporaries, increasing pressure and stack use.
  - Unreachable block deletion mutates predecessor edge pointers manually; CFG integrity depends on that cleanup being complete.
- Study notes: the pass order in `program::generate()` matters. Compare preconditions established in `bpf-base.cxx` with assumptions here, especially `dest/src0` conventions and stack layout comments.
