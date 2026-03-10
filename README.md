# Relational Database Management Systems (RDMS)

Course workspace for DBMS/SQL labs, ER diagrams, and mini‑projects. Everything lives in this repo so each lab stays together with its schema, queries, and notes.

---

## Current Contents

1) **ER Diagrams** (`ER Diagrams/`)
   - `attendanceManagment.jpeg`: ER diagram for an attendance management system (entities: Student, Course, AttendanceRecord, Faculty). Useful as a starting point for normalization or schema generation.

---

## Folder Layout (intended)

- `ER Diagrams/` – conceptual designs in JPEG/PNG. Add a short README per diagram if assumptions aren’t obvious.
- `labs/` – each lab in its own subfolder (`lab-01`, `lab-02`, …) containing:
  - `schema.sql` (DDL), `queries.sql` (DML/queries), and a brief `notes.md` with screenshots/results.
- `projects/` – bigger builds (e.g., library, banking, attendance). Keep an ER diagram + seed data + key stored procedures/triggers here.
- `reports/` – PDFs or markdown summaries for submissions.

---

## Suggested Workflow

1. Design: sketch ER diagram → drop into `ER Diagrams/`.
2. Build schema: write `schema.sql`; include `DROP TABLE IF EXISTS` guards for repeatable runs.
3. Seed data: keep sample inserts in `seed.sql` to make demos quick.
4. Queries/tests: store frequent queries in `queries.sql`; add `notes.md` with expected outputs.
5. Version control: commit after each lab milestone (diagram → schema → queries).

---

## Viewing & Running

- **View diagrams**: open the JPEG/PNG directly (`ER Diagrams/attendanceManagment.jpeg`).
- **Run SQL scripts** (example, MySQL/MariaDB):
  ```bash
  mysql -u <user> -p <database> < labs/lab-01/schema.sql
  mysql -u <user> -p <database> < labs/lab-01/seed.sql
  mysql -u <user> -p <database> < labs/lab-01/queries.sql
  ```
  Adjust for other engines (PostgreSQL: `psql -f`, SQL Server: `sqlcmd -i`).

---

## Next Steps

- Add lab folders with schemas and sample data.
- Document any engine-specific quirks (collations, AUTO_INCREMENT vs. SERIAL, date functions).
- Extend the attendance ER diagram into full DDL and test cases.

