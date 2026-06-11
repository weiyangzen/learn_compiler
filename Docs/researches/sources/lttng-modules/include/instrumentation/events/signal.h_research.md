# Research: sources/lttng-modules/include/instrumentation/events/signal.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/signal.h`
- Purpose: traces signal generation and delivery, with compatibility handling for `siginfo` representation changes.
- Important symbols: macro `LTTNG_FIELDS_SIGINFO(info)`; events `signal_generate`, `signal_deliver`; legacy `<3.4` overflow events `signal_overflow_fail` and `signal_lose_info`.
- Version/config logic: `kernel_siginfo` vs `siginfo` split at `4.20+`; `signal_generate` prototype expands at `3.4+` to include `group` and `result`; old kernels keep queue overflow events.
- Dependencies: `linux/signal.h`, `linux/sched.h`, sentinel values like `SEND_SIG_NOINFO`, `SEND_SIG_PRIV`, optionally `SEND_SIG_FORCED`, and `k_sigaction`.
- Integration role: normalizes signal metadata into trace fields while safely handling non-pointer sentinel `info` cases.
- Risks/study notes: the siginfo macro is the key correctness point; it must not dereference pseudo-values like `SEND_SIG_NOINFO`. Semantic differences across kernel eras are encoded in macros rather than distinct event names.
