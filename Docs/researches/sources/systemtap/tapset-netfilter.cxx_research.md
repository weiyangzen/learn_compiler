# Research: sources/systemtap/tapset-netfilter.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-netfilter.cxx`
- Purpose: implements `netfilter` probes by generating one kernel callback and `nf_hook_ops` registration per probe.
- Important symbols/config:
  - Builder accepts `hook`, `pf`, optional `priority`.
  - `netfilter_derived_probe` normalizes symbolic protocol-family/hook/priority names into literal numeric strings; strict validation is enforced unless `guru_mode` is enabled.
  - `netfilter_var_expanding_visitor` maps context vars like `$hooknum`, `$skb`, `$in`, `$out`, `$verdict` into synthetic probe locals.
- Dependencies:
  - Kernel headers emitted into generated code: `<linux/netfilter.h>`, `<linux/skbuff.h>`, protocol headers, and local runtime helper `linux/netfilter.c`.
  - Translator helpers for local symbol synthesis and code emission.
- Integration role:
  - Emits version-specific callback signatures for many kernel netfilter API variants (`STAPCONF_NETFILTER_V44`, `_V41`, `_V313`, etc.).
  - Each generated callback copies requested context vars into probe-local storage, runs the SystemTap handler, and returns an `nf_verdict`.
- Risks:
  - The string-to-number mapping is intentionally manual and hardcoded; it must track kernel constant semantics without including those headers directly at elaboration time.
  - `$verdict` writes require guru mode; bad values can affect packet flow.
  - I/O context variable `$okfn` is recognized in the visitor but not populated in generated locals in this file, which is worth checking.
- Study notes:
  - The most important split is elaboration-time symbolic validation vs runtime generated callback ABI handling.
  - BPF backend support is explicitly absent (`warn_for_bpf`).
