# Getting started

## Goal

Depend on the package, parse a table, and run offline smoke.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Pin | Package **0.1.0** expects toolchain **Kyanos 1.0.105** |
| Smoke | `./scripts/build_smoke.sh` → `csv_smoke_ok` |

## Dependency

```toml
[dependencies.csv]
version = "0.1.3"
```

```bash
kyanos pkg add csv@0.1.3
```

## Batch sketch

```kya
mod csv;
import csv::parse_table;
import csv::record_get;

fn main() {
    match parse_table("name,age\nAda,36") {
        Ok(table) => {
            let age = record_get(&table.headers, table.rows.get(0), "age");
            // age == "36"
        }
        Err(e) => { /* e.code, e.line, e.column, e.message */ }
    };
}
```

## Streaming sketch

```kya
import csv::reader;
import csv::read_headers;

fn walk(text: string) {
    let mut r = reader(text);
    let _ = read_headers(&mut r);
    loop {
        match r.next() {
            None => { break; }
            Some(row) => {
                match row {
                    Ok(rec) => { /* rec.get(0) */ }
                    Err(e) => { return; }
                };
            }
        };
    };
}
```

## Smoke

```bash
export KYANOS_LIB=/path/to/kyanos/lib
./scripts/build_smoke.sh
# → csv_smoke_ok
```

Locks quoted commas/newlines, `""` → `"`, CRLF, round-trip, unclosed quote,
DoS `max_bytes`, streaming, headers, TSV, Excel BOM+comment+trim+flexible,
uneven strict fail, `Person` typed encode/decode.

## Pitfalls

- Expecting Excel trim/BOM/flexible without `excel()` / `options_excel()`.
- Using tip `std::encode::csv` for production DoS ceilings.

## Related

- [Reader](reader.md) · [Dialects and limits](dialects-and-limits.md) · [Errors](errors.md)
