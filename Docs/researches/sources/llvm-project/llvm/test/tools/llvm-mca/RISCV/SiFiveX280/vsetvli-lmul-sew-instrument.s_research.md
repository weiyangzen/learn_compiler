# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetvli-lmul-sew-instrument.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetvli-lmul-sew-instrument.s`
- Purpose: register-AVL version of the `vdiv.vv` vtype-sensitivity test.
- Important symbols/configuration: `vsetvli zero, a0, e8, m1` and `vsetvli zero, a0, e32, m8`, each followed by `vdiv.vv`, with `-timeline`.
- Visible dependency surface: X280 divide-sensitive resource model; `vsetvli` is still a 1-uOp side-effecting control op.
- Integration role: verifies the same large schedule jump as the immediate-form test: `128` -> `1024` latency/throughput on `vdiv.vv` as the vector configuration changes.
- Risks: like the immediate-form version, this is highly sensitive to scheduler retuning and produces large aggregate-cycle changes from small model edits.
- Study notes: useful as a paired test with the `vsetivli` variant when auditing whether modeling depends on the vector state itself or on the specific setup instruction form.
