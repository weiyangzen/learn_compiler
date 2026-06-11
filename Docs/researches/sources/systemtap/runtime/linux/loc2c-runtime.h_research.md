# Research: sources/systemtap/runtime/linux/loc2c-runtime.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/loc2c-runtime.h`
Purpose: large Linux-specific runtime support layer for generated probe code, especially register access and safe memory dereference/store. Key symbols/deps: register access macros (`k_fetch_register`, `u_fetch_register`), user-regset compatibility paths, `stp_user_access_begin/end`, segment-aware `__stp_get_either`/`__stp_put_either`, nofault dereference/store helpers (`_stp_deref*`, `_stp_store_deref*`, `kderef`, `uderef`, `kread`, `uwrite`), string/buffer helpers, and fallbacks for missing `pagefault_disable`. Integration/risk/study: this is the main probe-time memory safety substrate; risks center on subtle kernel-version differences around `set_fs`, user-access APIs, compat tasks, and fault suppression semantics.
