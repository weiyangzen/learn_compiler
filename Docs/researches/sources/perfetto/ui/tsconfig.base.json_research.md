# Research: sources/perfetto/ui/tsconfig.base.json

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/tsconfig.base.json`
Purpose: shared TypeScript compiler baseline for the UI; important configuration is `target: es2022`, `module: esnext`, `moduleResolution: bundler`, `strict: true`, `allowJs: true`, source maps enabled, and numerous no-implicit/no-unused checks. Dependencies: extended by `tsconfig.json`; integration role is enforcing strict typing and modern module semantics across the UI build. Risks/study notes: `useUnknownInCatchVariables` is deliberately disabled, so exception paths remain loosely typed.
