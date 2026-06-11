# Research: sources/lttng-modules/include/instrumentation/events/asoc.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/asoc.h`
- Purpose: LTTng tracepoints for ALSA SoC DAPM/jack/bias-level activity with kernel-version-adapted context structures.
- Key symbols/config: version-specific `asoc_snd_soc_dapm_context` or `asoc_snd_soc_card` classes, widget/path/jack events, constants `DAPM_DIRECT` and `DAPM_COMPONENT_NONE`.
- Dependencies/integration: depends on ALSA SoC internals and LTTng tracepoint macros; adapts to changed `snd_soc_dapm_context` API in newer kernels.
- Risks/study notes: many events just mirror kernel tracepoint families, so field availability changes across versions are the main maintenance risk.
