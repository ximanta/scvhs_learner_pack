# Demo: AI-Assisted Development of a Database Connection Utility

**Sprint:** S12 — JDBC\
**Date:** 31-07-2026

---

## What This Demo Contains

### Specification Template
[Spec_Template.md](../templates/Spec_Template.md)

### Decision Log Template
[Decision_Log_Template.md](../templates/Decision_Log_Template.md)

### Java Implementation Files

| File | Purpose |
|---|---|
| `Student.java` | Entity class |
| `DBConnectionManager.java` | DB connection and student retrieval |
| `Main.java` | Entry point |

---

## What the Demo Is About

The domain is a simple database connection utility consisting of `DBConnectionManager`, `Student`, and `Main`.

`DBConnectionManager` connects to a PostgreSQL database and retrieves rows from a `students` table, returning them as `Student` objects.

This demo shows how:
- An initial specification may miss certain robustness details
- AI-generated code reflects those gaps
- Validation helps identify issues (e.g., unclear error handling, missing safeguards)
- Code and specification are refined to improve correctness and clarity

---

## Writing Your Spec

### Comprehension Primitive

> Write one `DriverManager.getConnection()` call that opens a connection to a database, one `Statement.executeQuery()` call that runs a `SELECT` query, and one `ResultSet` while loop that prints a single column to the console.

### Constraints your spec must include

- Use the PostgreSQL JDBC driver to connect to PostgreSQL and query the `students` table
- Database URL, username (`postgres`), and password are hardcoded as constants in `DBConnectionManager`, chosen for simplicity at this stage
- Do not use Java collection classes (`ArrayList`, `List`); use a plain array
- Use a single fixed-size array of capacity 50; do not implement resizing logic
- If the table has more than 50 rows, stop reading further rows and exit gracefully
- Do not call `Class.forName()` for driver registration

### Acceptance criteria your spec must include

- `connect()` succeeds with valid credentials (verified via `Main`)
- `connect()` fails clearly with invalid configuration
- `getStudents()` returns every row when the table has 50 or fewer rows (verified by comparing the returned count against a known row count)
- `getStudents()` stops at 50 rows and exits gracefully when the table has more than 50 rows
- `getStudents()` handles empty table scenarios (returns zero records, no crash)

---

