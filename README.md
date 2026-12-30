# Building-a-Student-Database-Part-1

## Overview

This project shows how I automate loading data into a relational database. I wrote a Bash script that reads student and course information from CSV files and inserts it into a PostgreSQL database, linking students, majors and courses through related tables.

**Skills demonstrated:** Bash scripting, PostgreSQL, working with CSV data, relational database design (foreign keys), and automating repetitive data tasks.

It is part of the freeCodeCamp Relational Databases certification.

## Files

- `insert_data.sh`: Bash script that reads the CSV files and inserts the data into the database.
- `courses.csv`: majors and courses to load.
- `students.csv`: students (name, major and GPA) to load.

## How It Works

1. The script connects to the `students` database using `psql`.
2. It clears the tables so it can be run again without duplicating data.
3. It reads `courses.csv` line by line and inserts each major and course, then links them in the `majors_courses` table.
4. It reads `students.csv` and inserts each student with a reference to their major (students without a major are saved with an empty value).
5. It prints a message for every record inserted, so the progress is easy to follow.

## How to Run

1. Make sure PostgreSQL is running and the `students` database exists.
2. Make the script executable:
   ```bash
   chmod +x insert_data.sh
   ```
3. Run it:
   ```bash
   ./insert_data.sh
   ```

## Example Output

```
TRUNCATE TABLE
Inserted into majors, Database Administration
Inserted into courses, Data Structures and Algorithms
Inserted into majors_courses, Database Administration : Data Structures and Algorithms
Inserted into students, Rhea Kellems
```

## What I Learned

- Running SQL queries from a Bash script with `psql -c`
- Reading CSV files with `while IFS="," read`
- Using conditions in Bash (`if`, `-z`) to handle missing data
- Connecting tables with foreign keys (students → majors → courses)
- Testing a script with small sample files before running it on the full data

## Notes

This project was completed as part of the freeCodeCamp Relational Databases curriculum. It contains no credentials or personal data.
