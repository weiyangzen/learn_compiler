# Research: sources/lttng-modules/src/lttng-kretprobes.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-kretprobes.c`
Purpose: implements return-probe integration, including paired entry/exit events sharing one `kretprobe`.

Important symbols/configuration: `struct lttng_krp` owns the kernel `kretprobe`, symbol/addr targeting, two event pointers (`entry`/`exit`), registration refcount, and allocation kref; `_lttng_kretprobes_handler()` is the common runtime handler; `lttng_kretprobes_create_krp()` and `lttng_kretprobes_init_event()` build shared state.

Dependencies: kretprobe wrapper APIs, ring buffer/counter/notifier dispatch, session trackers, and module refcounting.

Integration role: `lttng-events.c` creates two logical events (`*_entry`, `*_exit`) from one enabler and one shared `lttng_krp`; registration is reference-counted so the underlying kernel probe exists once while either side is active.

Risks: shared lifetime is subtle: event private cleanup decrements `kref_alloc`, while register/unregister uses separate `refcount_register`; bugs here would double-unregister or leak probes. Entry/exit payload contains `ip` and `parent_ip`, so ABI consumers depend on field order/types.

Study notes: unlike plain kprobes, event descriptors are distinct per logical event name, but the actual probe machinery is shared.
