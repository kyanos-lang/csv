# Errors

## Goal

Map failures to the `CsvError` code taxonomy.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Shape | `CsvError { code, line, column, message }` |
| Location | `line` / `column` are **1-based** when known; `0` = unknown |
| Describe | `describe(&e)` → stable `csv:…` string |
| Traits | Implements `Error` / `Display` / `From` → `SimpleError` |

## Codes

| Constant | Meaning |
| :--- | :--- |
| `ERR_PARSE` | Malformed CSV (unclosed quote, uneven fields when not flexible, …) |
| `ERR_LIMIT` | DoS / size ceiling |
| `ERR_UTF8` | Strict UTF-8 policy (**reserved**) |
| `ERR_ARG` | Caller argument (missing required field, …) |

Helpers: `err_parse`, `err_limit`, `err_utf8`, `err_arg`, `csv_error`.

## Pitfalls

- Treating `ERR_UTF8` as actively enforced by `utf8_strict` today.
- Ignoring `line`/`column` when reporting parse failures to operators.

## Related

- [Dialects and limits](dialects-and-limits.md) · [Reader](reader.md) · [Typed helpers](typed.md)
