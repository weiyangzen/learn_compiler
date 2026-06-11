# Research: sources/mold/third-party/zstd/tests/Makefile

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/Makefile`
Purpose: top-level build/test orchestration for zstd test binaries and scripts. Key configuration: imports `../lib/libzstd.mk`, constructs object lists for common/compress/decompress/legacy, defines multithread flags, many targets (`fullbench`, `fuzzer`, `zstreamtest`, `decodecorpus`, CLI tests, valgrind). Dependencies: make, compiler toolchain, optional pthreads, Python, QEMU, valgrind, shell utilities. Integration: canonical test/benchmark build entrypoint for this subtree. Risks/study notes: many platform/feature conditionals and some targets explicitly marked “broken”; target graph is broad and mixes build, run, and cleanup concerns.
