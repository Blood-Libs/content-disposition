# Changelog

All notable changes to `content_disposition` (`Blood-Libs/content-disposition`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **256-Byte Lookup Tables & Charset Classifier (`tables.blood`):** `TCHAR_LUT` (RFC 9110
  §5.6.2), `ATTR_CHAR_LUT` (RFC 8187 §3.2.1), `HEX_LUT`, `WS_LUT`, `HEX_UPPER`,
  `WIN1252_80_9F`, `is_tchar`, `is_attr_char`, `hex_nibble`, `is_ascii_ws`, `ascii_lower`,
  `is_valid_token_range`, `CharsetKind`, and zero-allocation `parse_charset_bytes` covering
  UTF-8, ISO-8859-1 / Latin-1, Windows-1252, and US-ASCII aliases.
- **Core Zero-Allocation & Owned Types (`types.blood`):** `FormatError`, `DispositionKind`,
  `ParamSpan`, `ParamIter`, `ContentDispositionView`, `DispositionType`, `FilenameSplit`,
  and `ParsedContentDisposition`.
- **Zero-Allocation Parser, Decoder & Sanitizer (`parse.blood`):** `parse_bytes`,
  `parse_bytes_range`, quote-aware `ParamIter.next` (handling `;` inside quotes and RFC 9110
  `\"`/`\\` `quoted-pair` escapes), `unescape_quoted_into`, `decode_ext_value_into`
  (RFC 5987 / RFC 8187 with UTF-8 validation and lenient `%` parity), RFC 2231 continuation
  assembly, RFC 6266 §4.3 `filename*` priority (`extract_filename_full_into`,
  `extract_filename_into`, `extract_name_into` + `*_range_into`), and anti-path-traversal +
  control-character sanitization (`sanitize_filename_into`, `sanitize_filename_in_place`).
- **Owned Ergonomic API (`owned.blood`):** `parse_content_disposition` with `DispositionType`
  and `std.OrderedMap<str, str>`, `sanitize_filename`, `.name()`, `.filename_full()`,
  `.filename()`, `.filename_split()` (parity with `content_disposition 0.4.0`), `.param()`,
  and `.param_count()`.
- **RFC 6266 / RFC 8187 Header Formatter (`format.blood`):** Zero-allocation
  `format_disposition_into`, `format_attachment_into`, `format_inline_into`, and
  `format_form_data_into` plus owned `format_attachment`, `format_inline`, and
  `format_disposition`.
- **Verification Suite:** 74 VM tests across `content_disposition_tests.blood` (60 unit,
  upstream `0.4.0` parity, Greenbytes `tc2231`, RFC 6266/8187/2231, sanitizer, LUT, and
  formatter tests) and `budget_property_tests.blood` (6 `@budget(max_heap_allocs: 0)` proofs,
  5 `std.Tape` property tests, and 3 zero-trap fuzz suites).
