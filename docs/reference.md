# Reference cheat sheet

## Package

| Field | Value |
| :--- | :--- |
| Import name | `csv` |
| Source | [github.com/kyanos-lang/csv](https://github.com/kyanos-lang/csv) |
| Version | **0.1.0** |
| Toolchain | **Kyanos 1.0.105** |
| Native | None (pure Kya) |
| Entry | `src/lib.kya` |

## Public exports (summary)

| Area | Symbols |
| :--- | :--- |
| Errors | `CsvError`, `describe`, `err_*`, `ERR_*` |
| Dialect | `Dialect`, `Limits`, `CsvOptions`, `rfc4180`, `excel`, `tsv`, `options_*`, `limits_default` |
| Records | `StringRecord`, `CsvTable`, `record_*` |
| Reader | `Reader`, `reader*`, `read_headers`, `parse*`, `parse_table*`, `parse_header*` |
| Writer | `Writer`, `writer_*`, `write*`, `write_rows*`, `write_record`, `writer_finish` |
| Typed | `require_field`, `require_named`, `field_i64` / `field_bool` / `field_f64`, `Person` |
| Version | `version()` → `"0.1.3"` |

## Smoke

| Path | Role |
| :--- | :--- |
| `scripts/build_smoke.sh` | Offline → `csv_smoke_ok` |

## Related docs in this tree

[Index](index.md) · [Overview](overview.md) · [Getting started](getting-started.md) ·
[Dialects and limits](dialects-and-limits.md) · [Records and tables](records-and-tables.md) ·
[Reader](reader.md) · [Writer](writer.md) · [Typed helpers](typed.md) · [Errors](errors.md)
