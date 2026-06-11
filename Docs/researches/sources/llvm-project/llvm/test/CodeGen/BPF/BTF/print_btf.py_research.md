# Research: sources/llvm-project/llvm/test/CodeGen/BPF/BTF/print_btf.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/BPF/BTF/print_btf.py`
- Purpose: ad-hoc BTF pretty-printer matching `bpftool`-style raw output for debugging test artifacts.
- Key symbols/config: `SafeDict`, kind/encoding maps, endian detection from magic, `print_btf()`, and per-kind decode branches for INT/STRUCT/ENUM/FUNC/etc.
- Dependencies/integration: Python stdlib only; intended for manual use with `llvm-objcopy --dump-section .BTF`.
- Risks/study notes: parser is deliberately permissive and warning-oriented rather than exception-heavy; helpful for understanding BTF layout and verifying generated metadata manually.
