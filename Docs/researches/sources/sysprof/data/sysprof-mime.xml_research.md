# Research: sources/sysprof/data/sysprof-mime.xml

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/data/sysprof-mime.xml`
- Purpose: registers Sysprof capture files with the desktop MIME database.
- Key symbols/config: defines `application/x-sysprof-capture`, `*.syscap` glob, and generic icon `org.gnome.Sysprof`.
- Dependencies/integration: installed only for GTK+libsysprof builds.
- Risks/study notes: icon name is fixed here, unlike desktop metadata which uses `@APP_ID@`; devel/nightly branding may therefore intentionally keep the stable icon identity.
