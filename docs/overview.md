# Overview and boundaries

## Goal

Provide an enterprise RFC 4180 CSV codec with explicit dialects and DoS limits,
without replacing the tip std floor or inventing silent Excel defaults.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Default | `rfc4180()` / `options_default()` — comma, `"`, LF write, strict field counts |
| Opt-in | Excel / TSV / BOM / trim / comments / flexible never silent |
| Result | Fallible APIs return `Result<T, CsvError>`; use `?` |
| Pure Kya | No native shim |
| vs std | Independent of tip `std::encode::csv` (minimal streaming for examples) |

## Shape

```text
text / rows
    |
    +-- parse* / parse_table* / Reader::next
    +-- write* / write_rows* / Writer::write_record
    |
  StringRecord / CsvTable / typed helpers
```

## Empty input / trailing newline

- Empty input → `Ok` empty row list (not an error).
- Writer emits a trailing LF (or CRLF) after each record when rows are present;
  empty table → `""`.

## Non-goals

- Replacing tip `std::encode::csv` as the language floor for examples
- Parquet / Iceberg / `herring` / `glacier` columnar formats
- Derive macros or `interface` methods returning `Result<Self, E>` (tip gap)
- Enforcing `utf8_strict` today (reserved)

## Related

- [Getting started](getting-started.md) · [Dialects and limits](dialects-and-limits.md)
