# Writer

## Goal

Emit CSV text from records or row vectors.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Batch | `write` / `write_opts`, `write_rows` / `write_rows_opts` |
| Stream | `Writer` via `writer_new` / `writer_with` / `writer_opts` |
| Trailing NL | Each emitted record ends with LF (or CRLF when `crlf_write`) |
| Empty | No rows → `""` |

## How to

| API | Role |
| :--- | :--- |
| `write` / `write_opts` | Encode `Vec<StringRecord>` |
| `write_rows` / `write_rows_opts` | Encode `Vec<Vec<string>>` |
| `write_record` / `Writer::write_record` | Append one record |
| `writer_finish` / `finish` | Final string |

Excel preset writes CRLF and may emit BOM when `strip_bom` is set on the dialect
used for write (match peer expectations).

## Pitfalls

- Expecting CRLF from the RFC default writer (LF only).
- Dropping the writer without `finish` when using the streaming path.

## Related

- [Dialects and limits](dialects-and-limits.md) · [Reader](reader.md)
