# csv

Enterprise **RFC 4180 CSV codec** for Kyanos: dialects, DoS limits, streaming
`Reader`/`Writer`, `StringRecord`/`CsvTable`, and typed helpers. Pure Kyanos.
Excel / TSV / BOM / trim / flexible / comments are **opt-in** — never silent
default drift. Prefer over `std::encode::csv` in apps.

| | |
|---|---|
| Package | **`csv` 0.1.3** |
| Requires Kyanos | **1.0.105** |
| Native | None |
| Docs | [docs/index.md](docs/index.md) |

## Documentation

Field notes: [docs/index.md](docs/index.md) — dialects/limits,
records, reader/writer, typed helpers, and errors.

## Usage

```toml
[dependencies]
csv = "0.1.3"
```

```kya
mod csv;
import csv::parse_table;
import csv::record_get;

let table = parse_table("name,age\nAda,36")?;
let age = record_get(&table.headers, table.rows.get(0), "age");
```

## Smoke

```bash
export KYANOS_LIB=/path/to/kyanos/lib
./scripts/build_smoke.sh
# → csv_smoke_ok
```

Catalogue: [Packages](https://kyanoslang.org/packages).
