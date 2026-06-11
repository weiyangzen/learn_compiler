# Research: sources/perfetto/src/kallsyms/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/BUILD.gn`
Purpose: GN build file for kernel symbolization code, tests, and optional benchmarks. It separates production parser code from validation/perf harnesses.

Important configuration: `source_set("kallsyms")` builds `kernel_symbol_map` and `lazy_kernel_symbolizer`; `perfetto_unittest_source_set("unittests")` adds both unit test files; benchmarks are conditionally built behind `enable_perfetto_benchmarks`. Integration role: build boundary for kernel symbol lookup support used elsewhere in tracing. Study note: benchmark target also depends on `../base:test_support`.
