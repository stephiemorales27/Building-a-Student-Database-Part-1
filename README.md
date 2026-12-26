# Building-a-Student-Database-Part-1

A Bash script that reads data from CSV files and loads it into a PostgreSQL database of students, majors and courses. Built as part of the freeCodeCamp **Relational Databases** certification.

## What it does

- Clears the tables before each run (`TRUNCATE`), so the script can be executed many times without duplicating data.
- Reads `courses.csv` and inserts each major and course, avoiding duplicates.
- Links majors and courses in the `majors_courses` table.
- Reads `students.csv` and inserts each student with their major and GPA (missing values are stored as `NULL`).
- Prints a message for every successful insert.

## Database structure

| Table | Description |
|---|---|
| `majors` | Major names with their `major_id` |
| `courses` | Course names with their `course_id` |
| `majors_courses` | Relationship between majors and courses (many-to-many) |
| `students` | Students with `first_name`, `last_name`, `major_id` and `gpa` |

## Files

- `insert_data.sh` – Bash script that loads the data
- `courses.csv` – Majors and courses data
- `students.csv` – Students data
- `students.sql` – Database dump to restore the structure and data

## Requirements

- PostgreSQL
- Bash

## How to run

1. Restore the database from the dump:
   ```bash
   psql -U postgres < students.sql
   ```
2. Make the script executable:
   ```bash
   chmod +x insert_data.sh
   ```
3. Run it:
   ```bash
   ./insert_data.sh
   ```

## Example output

```
TRUNCATE TABLE
Inserted into majors, Database Administration
Inserted into courses, Data Structures and Algorithms
Inserted into majors_courses, Database Administration : Data Structures and Algorithms
Inserted into students, Rhea Kellems
```

## What I learned

- Running SQL queries from a Bash script with `psql -c`
- Reading CSV files with `while IFS="," read`
- Conditional logic in Bash (`if`, `-z`)
- Handling relationships between tables with foreign keys 
