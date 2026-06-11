# Research: sources/perfetto/ui/src/core/workspace_manager.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core/workspace_manager.ts`
- Purpose: minimal in-memory `WorkspaceManager` implementation with a built-in `defaultWorkspace`, creation/removal of user workspaces, and current-workspace switching.
- Important symbols/config: `DEFAULT_WORKSPACE_NAME`; feature flag `defaultWorkspaceEditable` controls `defaultWorkspace.userEditable`; `switchWorkspace()` guards membership via `assertTrue`.
- Dependencies/integration/risks: depends on `Workspace` model and `featureFlags`; used by trace/UI code that enumerates `all` and mutates the active workspace. Risk: the default workspace editability is read once in the constructor, so runtime flag changes need recreation/reload to take effect.
