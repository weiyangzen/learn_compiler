# Research: sources/perfetto/ui/src/frontend/post_message_handler.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/post_message_handler.ts`
- Purpose: handles cross-window/iframe messaging for opening traces, scrolling to ranges, PING/PONG readiness, help toggling, and CSS constant reload.
- Key symbols: `isTrustedOrigin()`, `postMessageHandler()`, `sanitizePostedTrace()`, `scrollToTimeRange()`, origin persistence in `trustedOrigins`, `PostedTrace`/`PostedScrollToRange`.
- Dependencies/integration: uses `AppImpl` trace-opening APIs, modal confirmation, app-state GCS loading/parsing, CSS/help modules, and `window.postMessage` plumbing.
- Risks/study notes: trust logic mixes hardcoded corp domains, localhost, same-origin, and user-saved origins; `sanitizeString` is permissive but lossy; event listener may be removed after first trace unless `keepApiOpen`; repeated polling for scroll-to-range is bounded but timer-based.
