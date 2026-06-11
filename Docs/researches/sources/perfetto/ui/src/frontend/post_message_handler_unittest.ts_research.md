# Research: sources/perfetto/ui/src/frontend/post_message_handler_unittest.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/post_message_handler_unittest.ts`
- Purpose: unit coverage for origin trust classification.
- Key symbols: tests for baked-in trusted origins, `localStorage`-based trusted origins, corp/googler/proxy host patterns, localhost/IPv6 cases.
- Dependencies/integration: exercises only `isTrustedOrigin()`.
- Risks/study notes: no test coverage for full `postMessageHandler()` control flow, trace sanitization, modal prompting, or `PING`/`PONG`.
