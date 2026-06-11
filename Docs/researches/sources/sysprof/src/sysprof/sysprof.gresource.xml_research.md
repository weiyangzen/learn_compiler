# Research: sources/sysprof/src/sysprof/sysprof.gresource.xml

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof.gresource.xml`
- Purpose: GTK resource manifest for the Sysprof UI and bundled assets.
- Important symbols/configuration: exports UI templates, menus, CSS, and symbolic SVG icons under `/org/gnome/sysprof`; `xml-stripblanks` preprocessing is enabled for most UI/XML assets.
- Dependencies/integration: resource paths match `gtk_widget_class_set_template_from_resource()` calls in widgets like `sysprof-window` and `sysprof-weighted-callgraph-view`.
- Risks/study notes: missing or renamed files here become runtime template/resource failures; it is also the canonical inventory of UI resources compiled into the frontend binary.
