# Table Data

The table data section stores table rows as CSV.

```text
--- table:<table_name>:data
```

## Rules

- The first CSV row is the header.
- Header names must exactly match schema column names in schema order.
- Each following row is one record.
- Values are serialized according to their CSDB type.
- CSV uses UTF-8.
- The delimiter is comma.
- The quote character is double quote.
- Embedded quotes are escaped by doubling them.
- Line endings should be LF.

## Column Order

CSV columns must appear in schema order. Readers must reject CSV headers that do not exactly match the schema column order.

## Nulls

All column types are nullable unless the column is listed in `required` or is part of a declared primary key.

For a nullable column, an unquoted empty CSV field represents null, regardless of the column's declared type.

Writers must serialize null as an unquoted empty CSV field.

```csv
id,end_time
s_001,
```

An empty string is not null. It must be quoted and must still be valid for the declared column type:

```csv
id,note
s_001,""
```

When a writer receives an explicit null value for a nullable column, that explicit null must be preserved as null and must not be replaced by a default value.

## Example

```csv
id,worker_id,start_time,end_time,hourly_pay,metadata
s_001,w_001,2026-01-01T09:00:00Z,2026-01-01T17:00:00Z,25.00,"{""source"":""manual""}"
s_002,w_001,2026-01-02T09:00:00Z,,25.00,"{""source"":""timer""}"
```

## Stored Computed Fields

If a computed field has `stored: true`, it must appear in the CSV header and every data row.

If a computed field has `stored: false`, it must not appear in the CSV data unless it is also declared as a normal column.
