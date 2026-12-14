# Typed helpers

## Goal

Decode and encode strongly typed fields without inventing derive macros.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Requires | `require_field` / `require_named` → `ERR_ARG` when missing |
| Scalars | `field_i64` / `field_bool` / `field_f64` |
| Example | `Person` with inherent `from_record` / `to_record` |

## How to

```kya
import csv::Person;
import csv::require_named;
import csv::field_i64;

// Tip does not yet allow interface methods returning Result<Self, E>.
// Use inherent methods named from_record / to_record (see Person).
let person = Person::from_record(&headers, &row)?;
let out = person.to_record();
```

Helpers parse string fields; invalid numbers surface as errors from the typed
path (see smoke / `Person` for the supported shapes).

## Pitfalls

- Expecting auto-derived `CsvRecord` traits — not shipped.
- Assuming tip `interface` + `Result<Self>` works today.

## Related

- [Records and tables](records-and-tables.md) · [Errors](errors.md)
