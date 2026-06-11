# Research: sources/lttng-modules/src/wrapper/kallsyms.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/wrapper/kallsyms.c`
Obtains `kallsyms_lookup_name()` on kernels where it is not directly callable, using a temporary kprobe and architecture-specific address adjustments.

Important symbols:
`do_get_kallsyms()` registers a kprobe on `kallsyms_lookup_name`, extracts the callable address, unregisters, and caches it.
`wrapper_kallsyms_lookup_name()` lazily resolves and then calls the cached symbol, again wrapped with `wrapper_irq_ibt_save()/restore()`.
Architecture helpers handle PPC64 ABI v1/v2 and ARM Thumb2 quirks.

Dependencies and integration:
Requires `CONFIG_KPROBES` on kernels >= 5.7. This wrapper underpins other compatibility code such as page allocation and IRQ descriptor wrappers.

Risks/study notes:
This is deliberately hacky kernel-internals plumbing. Arch-specific function descriptor handling is easy to break. If resolution fails, many downstream wrappers may quietly degrade.
