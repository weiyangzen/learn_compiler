# Research: sources/lttng-modules/include/wrapper/file_ref.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/file_ref.h`
Wrapper for file reference counting across the new `file_ref` API boundary in kernel 6.13. On new kernels it uses `file_ref_get/put`; older kernels fall back to direct `f_count` manipulation.
Important symbols are `lttng_file_ref_get` and `lttng_file_ref_put`. Risk is that the pre-6.13 fallback ignores saturation/edge semantics of the newer API and always returns `true`.
