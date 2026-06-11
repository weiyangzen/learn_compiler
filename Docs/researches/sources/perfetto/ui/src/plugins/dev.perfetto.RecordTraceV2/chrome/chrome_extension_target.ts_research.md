# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target.ts`
- Purpose: `RecordingTarget` for browser tracing via a Chrome extension.
- Important symbols/config: fixed `EXTENSION_ID`, `connectIfNeeded()`, `trackEventDescriptorPromise`, extension message dispatch, `invokeExtensionMethod()`, `emitsCompressedtrace`.
- Dependencies/integration: uses `chrome.runtime.Port`, protobuf decode helpers, `ChromeExtensionTracingSession`, and converts descriptors into a synthetic tracing service state.
- Risks/study notes: extension existence is inferred indirectly through version reply vs disconnect; message handling is version-gated for categories vs full descriptor.
