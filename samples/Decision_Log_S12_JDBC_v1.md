# AI Decision Log

**Sprint:** 12, JDBC\
**Spec file referenced:** `Spec_S12_JDBC_v1.md`\
**AI-generated files reviewed:** `Student.java`, `DBConnectionManager.java`, `Main.java`

---

## Constraint Entries

### Constraint-Entry 1: Use PostgreSQL JDBC driver to connect to PostgreSQL and query the `students` table
**Match with spec:** Yes\
**Issue:** None\
**Check:** n/a\
**Fix:** No change

---

### Constraint-Entry 2: Database URL, username (`postgres`), and password are hardcoded as constants in `DBConnectionManager`, chosen for simplicity at this stage
**Match with spec:** No\
**Issue:** Reads configuration from environment variables instead of hardcoding.\
**Check:** Compared against the spec's stated decision to hardcode\
**Fix:** Replace environment-variable reads with hardcoded constants for URL, username, and password

---

### Constraint-Entry 3: Do not use Java collection classes (`ArrayList`, `List`); use a plain array
**Match with spec:** Yes\
**Issue:** None\
**Check:** n/a\
**Fix:** No change

---

### Constraint-Entry 4: Use a single fixed-size array of capacity 50; do not implement resizing logic
**Match with spec:** No\
**Issue:** `resizeArray()` and `trimArray()` helper methods grow the array dynamically past its initial size\
**Check:** Compared against a plain fixed-size array with no resize methods\
**Fix:** Remove `resizeArray()` and `trimArray()`; use a single fixed-size array of capacity 50

---

### Constraint-Entry 5: If the table has more than 50 rows, stop reading further rows and exit gracefully
**Match with spec:** Not reviewed\
**Issue:** n/a\
**Check:** n/a\
**Fix:** n/a

---

### Constraint-Entry 6: Do not call `Class.forName()` for driver registration
**Match with spec:** No\
**Issue:** Calls `Class.forName()` to register the JDBC driver, which is not required with a modern driver\
**Check:** Verified against modern JDBC usage\
**Fix:** Remove the `Class.forName()` line

---

## Acceptance Criterion Entries

### Acceptance-Criterion-Entry 1: `connect()` succeeds with valid credentials (verified via `Main`)
**Match with spec:** Yes\
**Issue:** None\
**Check:** n/a\
**Fix:** No change

---

### Acceptance-Criterion-Entry 2: `connect()` fails clearly with invalid configuration
**Match with spec:** No\
**Issue:** `main()` declares `throws SQLException` and lets it propagate uncaught instead of failing clearly\
**Check:** Reviewed method signature\
**Fix:** Wrap the call in a try-catch inside `main()` and print a clear error message

---

### Acceptance-Criterion-Entry 3: `getStudents()` returns every row when the table has 50 or fewer rows (verified by comparing the returned count against a known row count)
**Match with spec:** Yes\
**Issue:** None\
**Check:** n/a\
**Fix:** No change

---

### Acceptance-Criterion-Entry 4: `getStudents()` stops at 50 rows and exits gracefully when the table has more than 50 rows
**Match with spec:** Not reviewed\
**Issue:** n/a\
**Check:** n/a\
**Fix:** n/a

---

### Acceptance-Criterion-Entry 5: `getStudents()` handles empty table scenarios (returns zero records, no crash)
**Match with spec:** Not reviewed\
**Issue:** n/a\
**Check:** n/a\
**Fix:** n/a

---

## Summary

**Total checked:** 11\
**Issues found:** 4

**Correct:**
- JDBC/PostgreSQL connection setup
- Array-only student storage (no `ArrayList`/`List`)
- PostgreSQL JDBC driver usage
- `connect()` success path
- `getStudents()` returning every row within the 50-row capacity

**Main issues:**
- Configuration read from environment variables instead of the spec's hardcoded-constants decision (Constraint-Entry 2)
- Unrequested array-resizing logic added beyond the spec (Constraint-Entry 4)
- Unneeded legacy driver-registration call (Constraint-Entry 6)
- Unhandled `SQLException` in `main()` that fails the "fails clearly" criterion (Acceptance-Criterion-Entry 2)

---

## Reflection

The AI produced working code but added logic the spec explicitly excluded — dynamic array resizing and environment-variable configuration. Writing precise constraints stops the AI from improvising. The `Class.forName()` call is a pattern from older JDBC tutorials; always check whether the AI is following the spec or a remembered pattern from its training data.
