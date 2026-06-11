# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page_utils.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page_utils.ts`
- Purpose: reusable showcase scaffolding for widget demos plus small documentation helper.
- Important symbols: `Options`, `EnumOption`, `TransformOptions<T>`, `WidgetShowcase<T>`, `renderWidgetShowcase()`, `renderDocSection()`.
- Dependencies/integration: uses Perfetto form widgets (`Select`, `TextInput`, `Form`, `FormLabel`, `Switch`) and shared page CSS classes.
- Risks/study notes: state is stored in untyped `Record<string, unknown>` and cast back to `TransformOptions<T>`. Number input parsing uses `Number.parseInt`, so empty/invalid input becomes `NaN`; string/number controls return vnode arrays, relying on `Form` to accept flat child arrays.
