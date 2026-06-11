# Research: sources/perfetto/ui/src/chrome_extension/manifest.json

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/manifest.json`
Chrome extension MV3 manifest. Important configuration: name/version, `minimum_chrome_version` `116.0.0.0`, permissions `declarativeContent` and `debugger`, service worker `chrome_extension_bundle.js`, and a restricted `externally_connectable.matches` list. Security-wise the comments highlight the main risk surface: permitting external origins to trigger browser tracing.
