# Research: sources/systemtap/testsuite/systemtap.bpf/bpf-target.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.bpf/bpf-target.c`
- Purpose/integration: userspace BPF probe target; globals `a`, `i`, `j`, and `k` are mutated or passed by address so BPF-side variable reading can be tested.
- Key points/risks/study: the file comment says compile with `-g` and without `-O`, which is the essential configuration; `foo` increments a `long*`, `bar` only consumes pointers to keep symbols/locations available; behavior is trivial, debug info is the real product.
