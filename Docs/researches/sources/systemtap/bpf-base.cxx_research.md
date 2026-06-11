# Research: sources/systemtap/bpf-base.cxx

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-base.cxx`
- Defines core BPF IR behavior: operand printing, instruction classification, opcode/helper lookup tables, CFG block/edge mechanics, and low-level program builders.
- Important symbols:
  - `value::print`, `insn::insn`, `insn::print`, `block::print`, `program::print`.
  - Opcode helpers: `is_jmp`, `is_move`, `is_ldst`, `is_binary`, `is_commutative`.
  - Table initializers/lookups: `init_bpf_opcode_tables`, `bpf_opcode_name`, `bpf_opcode_id`, `bpf_opcode_variant_imm`, `bpf_opcode_category`, `init_bpf_helper_tables`, `bpf_function_name`, `bpf_function_id`, `bpf_function_nargs`.
  - CFG/IR builders: `mk_ld`, `mk_st`, `mk_binary`, `mk_unary`, `mk_mov`, `mk_jmp`, `mk_call`, `mk_exit`, `mk_jcond`, `load_map`.
- Dependencies:
  - Local: `bpf-internal.h`, `elaborate.h`, `session.h`, `staputil.h`.
  - External ABI: Linux `bpf.h` opcode encodings via `bpf-internal.h`.
- Integration role: this is the construction layer used by translation and optimization passes before final emission to eBPF bytecode.
- Risks:
  - Global opcode/helper maps require explicit initialization before lookups; the file does not self-initialize them.
  - `program::~program()` intentionally leaks interconnected IR objects; acceptable for short-lived compilation, but notable for long-lived processes/tests.
  - `imm_map` is declared in `program` but `new_imm()` always allocates a fresh `value`, so the “store at most one of each IMM” comment is not matched here.
  - `opcode_name()` only covers the subset needed for current IR printing; unknown encodings print as internal bugs.
- Study notes: read `mk_*` methods together with `insn::print()` and `mark_sets`/`mark_uses`; they define the IR invariants later relied on by the optimizer.
