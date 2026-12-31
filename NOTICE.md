# NOTICE

`content_disposition` (`Blood-Libs/content-disposition`) is an independent, clean-room pure
Blood implementation of an HTTP `Content-Disposition` header parser, RFC 6266 / RFC 5987 /
RFC 8187 / RFC 2231 parameter decoder, anti-path-traversal filename sanitizer, and
RFC 6266 / RFC 8187 header formatter.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `content_disposition` `0.4.0` (2.76M+ downloads on crates.io)
  - **Repository:** <https://github.com/y0zong/content-disposition>
  - **Crates.io `content_disposition 0.4.0` VCS SHA-1 (`.cargo_vcs_info.json`):** `62330e3d606cbe32219300422f5922f55bedb3a2`
  - **Original License:** `MIT OR 0BSD` (`MIT OR BSD-0-Clause`)
  - **Original Provenance & Authors:** `y0zong` (`content-disposition`), derived from `staktrace/mailparse` (<https://github.com/staktrace/mailparse>) by Kartikaya Gupta and contributors.
- **Protocol & Test Specifications:**
  - **RFC 6266** — *Use of the Content-Disposition Header Field in the Hypertext Transfer Protocol (HTTP)* (including the Greenbytes `tc2231` interoperability test vectors).
  - **RFC 5987 / RFC 8187** — *Indicating Character Encoding and Language for HTTP Header Field Parameters*.
  - **RFC 2183 / RFC 2184 / RFC 2231** — *MIME Parameter Value and Encoded Word Extensions* (parameter continuations `*0` / `*0*`, `*1` / `*1*`, ...).
  - **RFC 9110 §5.6.2 / §5.6.4** — HTTP `token` (`tchar`) and `quoted-string` (`quoted-pair`) grammar.

## Semantics Implemented

- **Lookup Tables & Charsets (`tables.blood`):** 256-byte `TCHAR_LUT` (RFC 9110),
  `ATTR_CHAR_LUT` (RFC 8187), `HEX_LUT`, `WS_LUT`, `HEX_UPPER`, `WIN1252_80_9F`, and
  zero-allocation charset classification covering UTF-8, ISO-8859-1 / Latin-1, Windows-1252,
  and US-ASCII aliases.
- **Zero-Allocation Parser, Decoder & Sanitizer (`parse.blood`, `types.blood`):**
  `ContentDispositionView`, `ParamIter`, `ParamSpan`, quote-aware parameter scanning
  (supporting `;` inside quotes and RFC 9110 `\"`/`\\` `quoted-pair` unescaping),
  RFC 5987 / RFC 8187 `ext-value` decoding with UTF-8 validation, RFC 2231 multi-segment
  continuation assembly, RFC 6266 §4.3 `filename*`-over-`filename` precedence, and
  zero-allocation Unix/Windows anti-path-traversal + control-character sanitization
  (`sanitize_filename_into` / `sanitize_filename_in_place`).
- **Owned Ergonomic API (`owned.blood`):** `parse_content_disposition`,
  `ParsedContentDisposition`, `DispositionType`, `FilenameSplit`, `sanitize_filename`,
  and generic RFC 8187 / RFC 2231 decoding across all header parameters.
- **RFC 6266 / RFC 8187 Header Formatter (`format.blood`):** Zero-allocation
  `format_disposition_into`, `format_attachment_into`, `format_inline_into`, and
  `format_form_data_into` plus owned wrappers emitting both ASCII quoted fallback and
  `filename*=UTF-8''...`.

This repository contains no source code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26` and licensed
under the MIT License (see `LICENSE`).
