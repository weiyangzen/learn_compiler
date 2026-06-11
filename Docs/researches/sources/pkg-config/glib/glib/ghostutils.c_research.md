# Research: sources/pkg-config/glib/glib/ghostutils.c

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghostutils.c`
Implements hostname/IDNA utilities: nameprep-like cleanup, Punycode encode/decode, and IP-address parsing. Key pieces are Punycode constants/helpers (`encode_digit`, `decode_digit`, `adapt`, `punycode_encode`, `punycode_decode`), `nameprep()` with junk removal, lowercase/NFKC normalization, prohibited-codepoint checks, plus public `g_hostname_to_ascii()`, `g_hostname_to_unicode()`, `g_hostname_is_non_ascii()`, `g_hostname_is_ascii_encoded()`, and `g_hostname_is_ip_address()`. Dependencies include UTF-8/unicode helpers, `GString`, `GArray`, and `glibintl`; integration role is network-facing normalization/validation support without depending on external IDNA libraries. Risks/study notes: bidi checks are explicitly unimplemented, label length is enforced only during ASCII conversion, IP parsing is handwritten for portability, and the implementation targets older IDNA/nameprep rules rather than newer UTS46-style processing.
