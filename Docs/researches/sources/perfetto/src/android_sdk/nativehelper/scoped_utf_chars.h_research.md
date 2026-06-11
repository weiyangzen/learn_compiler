# Research: sources/perfetto/src/android_sdk/nativehelper/scoped_utf_chars.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/scoped_utf_chars.h`
RAII wrapper around `GetStringUTFChars` with move support and null checking. It is used via macros like `GET_UTF_OR_RETURN` in JNI entrypoints. Risk: `size()` calls `strlen` on the JNI UTF buffer, so embedded NUL semantics follow modified UTF-8 handling, not arbitrary byte arrays.
