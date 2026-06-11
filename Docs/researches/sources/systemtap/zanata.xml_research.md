# Research: sources/systemtap/zanata.xml

Source group: `group-007672-eb10d83da4ac`
Grouped report: `Docs/researches/groups/group-007672-eb10d83da4ac_research.md`

## `sources/systemtap/zanata.xml`
Purpose: localization service configuration for syncing SystemTap gettext translations with Zanata.

Important symbols/configuration:
- Service URL: `https://translate.zanata.org/zanata/`.
- Project identifiers: `project=systemtap`, `project-version=main`, `project-type=gettext`.
- Large `<locales>` list enumerates supported translation locales, including both regional and generic codes (`de-DE` and `de`, `zh-Hans-CN` and `zh-CN`, etc.).

Dependencies:
- Depends on Zanata’s config schema via the XML namespace `http://zanata.org/namespace/config/`.
- Operationally tied to gettext-based translation assets, though those files are not shown here.

Integration role:
- This is build/release tooling metadata rather than runtime code. It tells translation tooling which project/version/locales to synchronize.
- Relevant to source tree maintenance and packaging of localized messages.

Risks:
- Duplicate or overlapping locale codes may create ambiguity in translation workflows.
- `project-version` is pinned to `main`; release branch workflows may require separate handling elsewhere.
- The file reflects external service configuration; stale service URLs or unsupported locales would break localization automation.

Study notes:
- If researching i18n behavior, treat this as pipeline configuration only; it does not define runtime locale loading or message catalog mechanics.
