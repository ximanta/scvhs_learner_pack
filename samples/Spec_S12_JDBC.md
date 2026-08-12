# Spec_S12_JDBC_v1

**Sprint:** 12, JDBC\
**Mode:** 2 — Generate-then-Explain

## Purpose

Connect a Java application to a PostgreSQL database and fetch student records for use in the application.

## What to Build

### Artifact-1: `Student` (`src/entities`)

Represents a student with properties: `id`, `name`, `email`. Standard getters/setters and `toString()`.



### Artifact-2: `DBConnectionManager` (`src/db`)

Handles database connection and retrieves student data.

**Methods:**\
- `connect()` — establishes the database connection\
- `getStudents()` — returns student data as a plain array of `Student` objects

**Dependencies:**\
- PostgreSQL JDBC driver


### Artifact-3: `Main` (`src/app`)

Demonstrates usage of `DBConnectionManager` to connect and retrieve records.


## Comprehension Primitive
`DriverManager.getConnection()` call that opens a connection to a database, one `Statement.executeQuery()` call that runs a `SELECT` query, and one `ResultSet` while loop that prints a single column to the console.

```java
import java.sql.*;

public class JdbcPrimitive {
    public static void main(String[] args) throws Exception {
        Connection conn = DriverManager.getConnection(
            "jdbc:postgresql://localhost:5432/mydb", "postgres", "password");
        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery("SELECT name FROM students");
        while (rs.next()) {
            System.out.println(rs.getString("name"));
        }
    }
}
```

## Constraints

- Use the PostgreSQL JDBC driver to connect to PostgreSQL and query the `students` table
- Database URL, username (`postgres`), and password are hardcoded as constants in `DBConnectionManager`, chosen for simplicity at this stage
- Do not use Java collection classes (`ArrayList`, `List`); use a plain array
- Use a single fixed-size array of capacity 50; do not implement resizing logic
- If the table has more than 50 rows, stop reading further rows and exit gracefully
- Do not call `Class.forName()` for driver registration


## Acceptance Criteria

- `connect()` succeeds with valid credentials (verified via `Main`)
- `connect()` fails clearly with invalid configuration
- `getStudents()` returns every row when the table has 50 or fewer rows (verified by comparing the returned count against a known row count)
- `getStudents()` stops at 50 rows and exits gracefully when the table has more than 50 rows
- `getStudents()` handles empty table scenarios (returns zero records, no crash)
