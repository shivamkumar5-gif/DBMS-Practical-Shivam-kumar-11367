# DBMS Practical Assignment

**Student:** Shivam Kumar  
**Roll Number / ERP:** ERP-RU-25-11367  
**Database platform:** PostgreSQL  
**Coverage:** 10 selected practicals — 2 from each of 5 units

## Selected practicals

| Unit | Question | Practical |
|---|---|---|
| 1 | Q1.1 | University Database Blueprint |
| 1 | Q1.2 | Relational Database Design for a Clinic |
| 2 | Q2.1 | ER Model for a Campus Placement System |
| 2 | Q2.2 | Relational Model, Keys & Integrity Constraints |
| 3 | Q3.1 | Academic Records: DDL, DML & Constraints |
| 3 | Q3.2 | Retail Analytics Using Joins, Subqueries & Aggregates |
| 4 | Q4.1 | Functional Dependency & Candidate-Key Analyzer |
| 4 | Q4.2 | Normalization Case Study: 1NF to BCNF |
| 5 | Q5.2 | Automated Audit Trail Using Triggers |
| 5 | Q5.3 | Database Backup, Recovery & Relational-to-NoSQL Mapping |

## Repository layout

```text
DBMS-Practical-Shivam-Kumar-11367/
├── README.md
├── docs/
│   └── OUTPUTS.md
├── Unit_1/
│   ├── Q1_1/
│   │   ├── Q1_1_Practical.sql
│   │   ├── Practical_Writeup.md
│   │   └── outputs/
│   └── Q1_2/
├── Unit_2/
├── Unit_3/
├── Unit_4/
└── Unit_5/
```

Each question folder contains its practical write-up, SQL script (where supplied), and its related output image.

## Requirements

- PostgreSQL 14 or later
- pgAdmin or `psql`
- For Unit 5 Q5.3, PostgreSQL command-line utilities (`pg_dump`, `pg_restore`) and MongoDB shell or Compass may be needed for the examples described in the write-up.

## Run a SQL practical

1. Start PostgreSQL and connect using pgAdmin or `psql`.
2. Open the required practical's `.sql` file.
3. Read the script header and practical write-up before execution.
4. Run the script in the environment/database described by the practical.
5. Review the result grids and Messages tab.

Example from the repository root:

```bash
psql -U postgres -d postgres -f Unit_3/Q3_1/Q3_1_Practical.sql
```

Some scripts create or reset database objects. Run them in a test database, not against important existing data. Follow any script-specific instructions in its header and the matching `Practical_Writeup.md`.

## Output images

The `outputs/` folders retain the supplied sample-output images as references. If your instructor requires proof of your own execution, capture genuine screenshots after running the scripts and add them to the matching practical's `outputs/` folder. See [`docs/OUTPUTS.md`](docs/OUTPUTS.md).

## Submission checklist

- [ ] All 10 selected practical folders are present.
- [ ] Each supplied SQL script has been reviewed and tested.
- [ ] Practical write-ups are included.
- [ ] Required genuine execution screenshots have been captured, if requested.
- [ ] Student details and selected question numbers are correct.
- [ ] Repository is uploaded to GitHub with the intended visibility.

## Notes

- SQL script contents have been preserved; only their filenames and folder organization were standardized.
- The supplied practical write-ups and output images have been retained.
- The repeated per-folder `outputs/README.txt` files were consolidated into one shared guide at `docs/OUTPUTS.md`.
