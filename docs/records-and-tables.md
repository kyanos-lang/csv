# Records and tables

## Goal

Hold parsed rows and look up fields by index or header name.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Record | `StringRecord` — ordered field strings |
| Table | `CsvTable { headers, rows }` |
| Missing name | Soft getters vs `record_require` / typed requires |

## How to

| API | Role |
| :--- | :--- |
| `record_new` / `record_from_fields` / `record_push` | Build |
| `record_len` / `StringRecord::field_count` / `get` | Inspect |
| `record_get_i` | Field by index |
| `record_get` | Field by header name (headers + row) |
| `record_require` | Named field or error |

```kya
let age = record_get(&table.headers, table.rows.get(0), "age");
```

## Pitfalls

- Calling `record_get` without a populated headers record.
- Confusing soft empty string with a required-field failure — use
  `record_require` / `require_named`.

## Related

- [Reader](reader.md) · [Typed helpers](typed.md)
