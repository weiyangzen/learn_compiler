# Research: sources/perfetto/protos/third_party/statsd/shell_config.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/statsd/shell_config.proto`
Purpose: manual local copy of statsd shell subscription config types.

Important symbols/configuration: `StatsdShellSubscription` groups pushed `StatsdSimpleAtomMatcher` and pulled `StatsdPulledAtomSubscription`; pulled subscriptions add `freq_millis` and `packages`. Package is `perfetto.protos`.

Dependencies/integration: comments say this is a manual import of upstream statsd shell config and transitive dependencies, so wire compatibility with Android’s statsd shell schema is the key integration requirement.

Risks/study notes: because it is manually mirrored rather than imported, schema drift versus upstream is the main maintenance risk.
