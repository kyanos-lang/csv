# Reader

## Goal

Parse CSV in batch or stream rows with `Reader`.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Batch | `parse` / `parse_opts` → rows; `parse_table*` / `parse_header*` → headers + rows |
| Stream | `reader` / `reader_with` / `reader_opts`; `Reader::next`; `Iterator` |
| Headers | `read_headers` when dialect `has_headers` (or after construction) |
| Empty | Empty input → empty row list (`Ok`) |

## How to

| API | Role |
| :--- | :--- |
| `parse` / `parse_opts` | All rows as records |
| `parse_table` / `parse_table_opts` | Headers + body (`parse_header*` aliases) |
| `reader` / `reader_with` / `reader_opts` | Streaming constructors |
| `read_headers` | Consume header record into the reader |
| `next` | `Option<Result<StringRecord, CsvError>>` |

Uneven field counts fail with `ERR_PARSE` unless `flexible` is set.

## Pitfalls

- Forgetting `read_headers` when you need named access on a streaming walk.
- Mixing RFC strict counts with Excel-exported ragged rows without `flexible`.

## Related

- [Dialects and limits](dialects-and-limits.md) · [Records and tables](records-and-tables.md) · [Writer](writer.md)
