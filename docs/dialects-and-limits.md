# Dialects and limits

## Goal

Choose an explicit dialect and bound parse/write with DoS ceilings.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Default | RFC 4180 — no silent Excel drift |
| Exceed | Limit breach → `ERR_LIMIT` |
| Options | `CsvOptions { dialect, limits }` |

## Presets

| Preset | API | Notes |
| :--- | :--- | :--- |
| RFC 4180 | `rfc4180()` / `options_default()` | comma, `"`, LF write, strict field counts |
| Excel-ish | `excel()` / `options_excel()` | CRLF write, trim, strip BOM, flexible, `has_headers` |
| TSV | `tsv()` / `options_tsv()` | delimiter `TAB` (9) |

## `Dialect` fields

`delimiter`, `quote`, `crlf_write`, `trim`, `comment_byte` (0 = off; `#` = 35),
`has_headers`, `flexible`, `strip_bom`, `utf8_strict` (**reserved**).

Parser always accepts CR / LF / CRLF line endings; `crlf_write` affects emit only.

## Limits (defaults)

| Field | Default |
| :--- | ---: |
| `max_bytes` | 8 MiB |
| `max_rows` | 100_000 |
| `max_fields` | 1024 |
| `max_field_len` | 1 MiB |

`limits_default()` supplies these. Pair with a dialect via `CsvOptions`.

## Pitfalls

- Enabling `flexible` accidentally on strict interchange pipelines.
- Assuming `utf8_strict` rejects bad UTF-8 today — it does not yet.

## Related

- [Reader](reader.md) · [Writer](writer.md) · [Errors](errors.md)
