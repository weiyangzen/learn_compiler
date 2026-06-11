# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/FileContentProvider.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/FileContentProvider.java`
Purpose: minimal content provider exposing files from the app external files dir. Important logic: only `openFile` is implemented; it maps `uri.getPath()` into `getExternalFilesDir(null)` and opens a `ParcelFileDescriptor`. Dependencies: Android content-provider plumbing and external storage. Integration role: lets CTS shell-side helpers read app progress files without private-data access. Risks/study notes: no path sanitization beyond simple path join is visible here; acceptable for test-only exported providers but worth noting.
