# Research: sources/perfetto/src/android_sdk/nativehelper/scoped_string_chars.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/scoped_string_chars.h`
RAII wrapper around `GetStringChars`/`ReleaseStringChars` for UTF-16 `jstring` access, throwing `NullPointerException` on null input. Purpose is safe JNI string handling for code that needs UTF-16. Study note: unlike the Perfetto-specific `StringBuffer`, this preserves UTF-16 data.
