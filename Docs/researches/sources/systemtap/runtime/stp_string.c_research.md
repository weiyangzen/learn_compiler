# Research: sources/systemtap/runtime/stp_string.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stp_string.c`
String/UTF helpers plus printf-to-buffer wrappers for the runtime. Important functions are `_stp_snprintf`, `_stp_vscnprintf`, `_stp_decode_utf8`, `_stp_text_str`, and `_stp_convert_utf32`; dependencies include `_stp_vsnprintf`, `_stp_deref_nofault`, `MAXSTRINGLEN`, `strlcpy`, character classification helpers, and address-space selectors (`STP_USER_DS` / `STP_KERNEL_DS`). Integration role is safe-ish formatting and escaping of user/kernel strings for probe output. Risks: truncation logic is complex, UTF-8 validation is intentionally conservative/verbatim on malformed sequences, and faults during dereference degrade to `"<unknown>"`.
