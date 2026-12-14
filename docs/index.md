# csv — RFC 4180 CSV codec for Kyanos

Package source of truth for integrating **`csv`** (**0.1.0**): an enterprise
**CSV codec** with dialects, DoS limits, streaming, and typed helpers.

Aimed at Kyanos **developers**, **programmers**, and **architects** who parse
and write tabular text without silent dialect drift.

Pure Kya (no native shim). Requires toolchain **Kyanos 1.0.105**. Every
fallible call returns `Result<T, CsvError>`.

**Default dialect is RFC 4180.** Excel / TSV / comments / BOM / trim / flexible
columns are **opt-in**. Prefer this package over tip `std::encode::csv` in apps.
Historical richer batch codec lived as `app::data::csv` in kapp — use
`kpkgs/csv` for new work.

## What you will be able to do

- Batch-parse and write CSV under RFC, Excel, or TSV presets.
- Stream rows with `Reader` / `Writer`.
- Access headers and fields via `StringRecord` / `CsvTable`.
- Decode typed fields (`field_i64`, `Person::from_record`, …).

## Contents

- [Overview and boundaries](overview.md)
- [Getting started](getting-started.md)
- [Dialects and limits](dialects-and-limits.md)
- [Records and tables](records-and-tables.md)
- [Reader](reader.md)
- [Writer](writer.md)
- [Typed helpers](typed.md)
- [Errors](errors.md)
- [Reference cheat sheet](reference.md)

## Related reading

| Need | Go here |
| :--- | :--- |
| Package stub / pins | [../readme.md](../readme.md) |
| Tip minimal codec | `std::encode::csv` (examples / bootstrap only) |
| Registry catalogue | [Packages](https://kyanoslang.org/packages) |
