# Research: sources/lttng-tools/src/bin/lttng-sessiond/kern-modules.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/kern-modules.hpp`
- Purpose: declares kernel module compatibility constants and the small record type used by modprobe helpers.
- Important symbols: `KERN_MODULES_PRE_MAJOR/MINOR`, `KERN_MODULES_MAJOR/MINOR`; `kernel_module_property_load_policy`; `kern_modules_param { name, load_policy, loaded }`.
- Dependencies/configuration: consumed by `modprobe.cpp`.
- Integration role: metadata/config header for kernel tracer module loading/unloading logic.
- Risks/study notes: compatibility macros are only declarations here; actual enforcement in the provided subset is indirect via kernel tracer version checks elsewhere.
