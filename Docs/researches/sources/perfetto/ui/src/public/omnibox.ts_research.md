# Research: sources/perfetto/ui/src/public/omnibox.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/omnibox.ts`
- Purpose: public API for omnibox prompts and custom omnibox modes.
- Important symbols: `OmniboxModeDescriptor`, overloaded `OmniboxManager.prompt`, `registerMode`, `activateRegisteredMode`, `PromptChoices<T>`.
- Integration role: supports both transient user prompts and richer plugin-defined command/search modes.
- Risk/study note: overload-heavy API is flexible but easy to misuse without careful typing.
