# Research: sources/lttng-tools/src/common/compat/pthread.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/pthread.hpp`
- Purpose: portable wrappers for thread naming/getting thread names across libc/OS variants.
- Important symbols: `lttng_pthread_setname_np`, `lttng_pthread_getname_np`, `LTTNG_PTHREAD_NAMELEN`, multiple feature-test branches, Linux `prctl` fallback.
- Dependencies/integration: used by threading code that wants best-effort naming without scattering platform ifdefs.
- Risks/study notes: name length policy is normalized to return `ERANGE` for too-long names; unsupported platforms return `-ENOSYS`; success/error conventions follow the underlying API imperfectly across branches.
