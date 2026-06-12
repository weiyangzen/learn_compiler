# Research: sources/pahole/pahole.c

## Purpose
`pahole.c` implements the main `pahole` command. It reports struct/union layouts and padding, filters types by name/layout/source/CU/language, reorganizes structs to reduce holes, encodes BTF, prints sorted or statistical type summaries, and can pretty-print raw binary records using debug type information.

## Important APIs/Data Structures
The command is driven by global `struct conf_fprintf conf` and `struct conf_load conf_load`, plus option-state globals for filters, BTF encoding, prettifying, and output formatting. Local `struct structure` stores unique class records in both a `struct rb_node` tree and a list. `struct btf_feature` maps `--btf_features` names to `conf_load` booleans. The raw-data path uses `struct prototype`, `struct type_instance`, and `struct class_member_filter`.

## Control Flow
`main()` parses a large argp table, initializes language filtering and dwarves state, opens optional prettify input, parses optional base BTF, creates `cus`, installs `pahole_stealer()`, and loads files. `pahole_stealer()` is the per-CU dispatcher: it filters CUs, optionally records pointer-table stats, handles BTF encoding, prints all classes when no `-C` is set, or resolves requested class/prototype entries and performs reorg/container/pointer/prettify actions. After loading, sorted output, unresolved-type diagnostics, final BTF encoding, and stats output are completed.

## Dependencies
The file depends on `argp`, pthread mutexes, libelfutils version checks, libbpf/BTF APIs, the local rbtree, and dwarves headers `dwarves.h`, `dwarves_emit.h`, `dwarves_reorganize.h`, `dutil.h`, and `btf_encoder.h`. It uses many shared type-model APIs, including CU iterators, class/member helpers, type emitters, BTF encoder lifecycle functions, and vmlinux path discovery.

## Integration Points
This is the central integration point for the dwarves suite. Listed shell tests exercise BTF encoding (`-J`, `--btf_encode_detached`, `--btf_features`), default vmlinux BTF lookup, flexible-array reporting, reproducible multi-threaded loading, and prettifying perf.data. `pfunct` tests consume BTF emitted by this command. The RPM spec packages `pahole`, installs its man page, and tracks release notes for many options present in this file.

## Risks
The file has broad global state, so interactions between options are complex. Sorted type output initially compares member names/offsets without member type identity to avoid concurrent CU races, then may require a second resort after loading. BTF feature parsing treats unknown non-strict features as ignorable, but `--btf_gen_all` calls `parse_btf_features("all", false)`, which is not listed as a feature name in this file and therefore relies on ignore behavior. Pretty-printing binary input supports only a limited expression/filter language and can fail when seeking backward in streams. Several cleanup paths are gated by `DEBUG_CHECK_LEAKS`, so normal process cleanup is mostly by exit.

## Test/Build Signals
Important build signals are successful linkage with libbpf, libelf/elfutils, pthreads, and the dwarves libraries. Runtime signals include `pahole -C TYPE FILE`, `pahole --sort FILE`, `pahole -J --btf_encode_detached=out.btf FILE`, `pahole --running_kernel_vmlinux`, and prettify invocations using `--header_type`, `--seek_bytes`, `--size_bytes`, `-C`, and `--prettify`. The listed tests cover BTF function consistency, flexible-array accounting, perf.data prettification, and reproducible parallel BTF output.
