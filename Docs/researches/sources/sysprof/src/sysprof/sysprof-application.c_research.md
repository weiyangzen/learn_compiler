# Research: sources/sysprof/src/sysprof/sysprof-application.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/sysprof-application.c`
- Purpose: `AdwApplication` subclass implementing Sysprof’s command-line behavior, window lifecycle, actions, and about/help flows.
- Important symbols/config:
  - CLI options: `--greeter`, `--version`.
  - `activate()` creates/presents a greeter window; `open()` opens files via `sysprof_window_open()` using a default `SysprofRecordingTemplate`.
  - `command_line()` collects file args from remote invocations, optionally triggers `new-window`, otherwise activates.
  - actions: `"new-window"`, `"about"`, `"help"`, `"quit"`.
  - readable property `"descendant-menu"` proxies a menu model from GTK application resources.
- Dependencies: libadwaita/GTK, gettext, local greeter/window/template/credits headers.
- Integration role: primary application controller for the GUI shell.
- Risks: command-line flow assumes all non-option args are files; no validation beyond `GFile` creation is visible here.
- Study notes: localization setup is repeated here even though `main.c` already does it, likely to cover class initialization paths.
