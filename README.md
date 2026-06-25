# csdb
A Comma Separated Database (CSDB) is a human-readable, text-based database format that can be used both as a portable exchange format and as a lightweight database backend

## Format Specification

This repository defines the CSDB file format: section layout, schema metadata, type rules, validation behavior, CSV data storage, and optional machine-readable indexes.

## Implementations

Database server behavior will be implemented by separate libraries and runtimes for popular programming languages. Those implementations should follow this specification while providing language-native APIs, query support, authentication, and operational behavior.

## Goals

- Human-readable and editable.
- Git-friendly text storage.
- One file per database.
- Multiple relational tables per file.
- Portable table schemas and values.
- Fast lookup through optional machine indexes.
- Relationships through foreign keys.
- Structured comments that survive parsing.
- Database server behavior.
- Authentication or permissions.
- A query language.
