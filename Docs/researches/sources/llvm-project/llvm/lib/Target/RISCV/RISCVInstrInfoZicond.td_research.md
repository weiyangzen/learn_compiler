# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicond.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicond.td`
- Purpose: defines `Zicond` conditional-zero instructions and their DAG nodes.
- Important symbols/configuration: SDNodes `riscv_czero_eqz`/`riscv_czero_nez`; instructions `CZERO_EQZ` and `CZERO_NEZ`; patterns also match through `riscv_seteq/setne`.
- Dependencies: uses ordinary ALU R-type template and `HasStdExtZicond`.
- Integration role: lowers branchless conditional masking/select idioms into compact instructions, including forms where the condition value has already been canonicalized to seteq/setne.
- Risks: simple file, but semantic inversion in some patterns (`eqz` mapping to `CZERO_NEZ` under `seteq`) is intentional and easy to break if “simplified.”
- Study notes: the four secondary patterns are the interesting part; they avoid redundant condition-materialization glue.
