# Research: sources/systemtap/runtime/linux/runtime.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/runtime.h`
- Central Linux runtime umbrella header for the generated SystemTap kernel module. It pulls in kernel headers, compatibility shims, runtime source fragments (`alloc.c`, `copy.c`, `sym.c`, `stat.c`, optional `task_finder.c`, `perf.c`, `unwind.c`), and declares module init/exit plumbing.
- Important compatibility/config points: `strlcpy` fallback for Linux 6.8+, `set_fs()` replacement macros (`STP_KERNEL_DS`, `STP_USER_DS`), `fallthrough`, `clamp`, hlist wrapper macros, `preempt_enable_no_resched`, `rcu_dereference_sched`, privilege helpers, and many `kallsyms_*` fallback pointers for unexported kernel symbols.
- Integration role: this file effectively assembles the runtime binary by `#include`-ing `.c` fragments and exposing common globals like `systemtap_wq`, `stap_hash_seed`, `_stp_transport_failures`, `_stp_seq`, and module lifecycle functions `stap_init_module` / `stap_cleanup_module`.
- IBT handling is notable: `ibt_save`, `ibt_restore`, `ibt_wrapper`, and `void_ibt_wrapper` temporarily disable Intel IBT around indirect calls into resolved kernel symbols, which is ABI-sensitive on newer x86 kernels.
- Risks/study notes: very macro-heavy and version-gated; behavior depends on many `STAPCONF_*` defines. Because it directly includes implementation files, symbol visibility and compile order matter. The many `kallsyms_*` fallbacks signal frequent reliance on internal kernel ABI details.
