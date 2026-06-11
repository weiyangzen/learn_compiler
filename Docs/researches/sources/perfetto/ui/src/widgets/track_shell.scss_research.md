# Research: sources/perfetto/ui/src/widgets/track_shell.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/track_shell.scss`
- Purpose: presentation layer for Perfetto track headers/shells, sticky summary behavior, buttons, subtitle placement, drag/drop indicators, and error-state canvas.
- Key styling/config: CSS variables `--height`, `--depth`, `--sticky-top` control layout and sticky stacking; summary/expanded states recolor the shell; buttons/subtitles/chips/title popup zones are grid-positioned.
- Integration: coupled to `track_shell.ts` DOM structure and drag class names.
- Risks/study notes: sticky stacking relies on depth-derived z-index math; error canvas uses striped background mixins; lite mode hides title text by making it transparent rather than removing it.
