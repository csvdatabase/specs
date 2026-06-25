# CSDB v1 Specification

CSDB is a single-file, multi-table, text database format. It stores human-authored database metadata, table schemas, and CSV table data, plus optional machine-readable indexes and caches at the bottom of the file.

## Required Sections

Every CSDB file starts with:

```text
--- csdb
```

Each table then has two required human sections:

```text
--- table:<table_name>:schema
--- table:<table_name>:data
```

Machine sections are optional. When machine indexing is enabled, machine sections must appear at the bottom of the file.

## Specification Files

- [File Structure](01-file-structure.md)
- [Database Section](02-database-section.md)
- [Table Schema](03-table-schema.md)
- [Table Data](04-table-data.md)
- [Row Index](05-row-index.md)
- [Relationships and Joins](06-relationships-and-joins.md)
- [Types and Values](07-types-and-values.md)
- [Validation](08-validation.md)
- [Comments](09-comments.md)
- [Complete Example](10-complete-example.md)
- [Machine Sections](11-machine-sections.md)
