# Research: sources/systemtap/runtime/linux/netfilter.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/netfilter.c`
Purpose: compatibility shim reintroducing global-style `nf_register_hook()` / `nf_unregister_hook()` when kernels only expose netns-aware APIs. Key symbols/deps: `for_each_net`, `nf_register_net_hook`, `nf_unregister_net_hook`, rollback logic on partial failure. Integration/risk/study: lets higher-level netfilter probe code keep a uniform registration model; risk is semantic mismatch because “global hooks” are emulated by iterating current namespaces.
