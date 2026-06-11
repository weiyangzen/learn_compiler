# Research: sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.c`
Purpose: fake ABI0 shim library exposing the legacy-detection symbol and invoking an ABI1 canary constructor-side. Important symbols: `init_usterr`, `ltt_probe_register`, constructor `fake_ust_ctor`; deps: local fake header. Integration role: emulates enough of old `liblttng-ust.so.0` for conflict tests without the real ABI0 library; risk/study note: constructor behavior is intentionally intrusive because it validates symbol interaction across ABIs.
