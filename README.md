# SQL Server Learning

A structured, practical, and beginner-friendly journey to learning **SQL and Microsoft SQL Server**, covering database fundamentals, SQL queries, database design, advanced SQL concepts, performance optimization, and administration.

The goal of this repository is to build strong SQL fundamentals through organized notes, practical examples, exercises, and hands-on database practice.

---

## About This Repository

This repository contains my complete SQL Server learning materials, organized chapter by chapter.

I use **Microsoft Azure SQL Database** as my learning environment and **SQL Server Management Studio (SSMS)** to write and execute SQL queries.

Each chapter contains explanations, practical SQL scripts, exercises, and solutions to help understand concepts through hands-on practice.

### Learning Objectives

- Understand database concepts and relational database management systems.
- Learn SQL syntax and Microsoft SQL Server (T-SQL).
- Create and manage databases, tables, and relationships.
- Perform CRUD operations and retrieve data efficiently.
- Understand joins, subqueries, CTEs, and window functions.
- Learn database design, normalization, and constraints.
- Work with views, indexes, stored procedures, and functions.
- Understand transactions, security, and database performance.
- Practice SQL through real-world problems and mini-projects.

---

## Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| Microsoft SQL Server | SQL database technology |
| Azure SQL Database | Cloud-based learning database |
| SQL Server Management Studio (SSMS) | Writing and executing SQL queries |
| Git | Version control |
| GitHub | Source code and learning documentation |
| Markdown | Notes and documentation |

---

## Repository Structure

```text
sql-server-learning/
│
├── README.md
│
├── 00-environment-setup/
├── 01-database-fundamentals/
├── 02-sql-server-introduction/
├── 03-database-and-table-creation/
├── 04-data-types-and-operators/
├── 05-inserting-and-modifying-data/
├── 06-select-and-filtering/
├── 07-sorting-and-distinct/
├── 08-aggregate-functions/
├── 09-group-by-and-having/
├── 10-string-functions/
├── 11-date-and-time-functions/
├── 12-numeric-and-conversion-functions/
├── 13-conditional-expressions/
├── 14-joins/
├── 15-subqueries/
├── 16-set-operators/
├── 17-constraints-and-keys/
├── 18-relationships-and-normalization/
├── 19-views/
├── 20-indexes/
├── 21-stored-procedures/
├── 22-user-defined-functions/
├── 23-triggers/
├── 24-transactions/
├── 25-variables-and-control-flow/
├── 26-temporary-tables-and-ctes/
├── 27-window-functions/
├── 28-advanced-querying/
├── 29-database-security/
├── 30-performance-and-optimization/
├── 31-backup-and-recovery/
│
├── practice/
│   ├── beginner/
│   ├── intermediate/
│   └── advanced/
│
├── mini-projects/
│
└── resources/
```

---

## Complete Learning Roadmap

The learning roadmap is divided into 32 chapters, starting with environment setup and progressing toward advanced SQL Server concepts.

| Chapter | Topic | Status |
|---|---|---|
| 00 | Environment Setup | ⬜ Not Started |
| 01 | Database Fundamentals | ⬜ Not Started |
| 02 | SQL Server Introduction | ⬜ Not Started |
| 03 | Database and Table Creation | ⬜ Not Started |
| 04 | Data Types and Operators | ⬜ Not Started |
| 05 | Inserting and Modifying Data | ⬜ Not Started |
| 06 | SELECT and Filtering | ⬜ Not Started |
| 07 | Sorting and DISTINCT | ⬜ Not Started |
| 08 | Aggregate Functions | ⬜ Not Started |
| 09 | GROUP BY and HAVING | ⬜ Not Started |
| 10 | String Functions | ⬜ Not Started |
| 11 | Date and Time Functions | ⬜ Not Started |
| 12 | Numeric and Conversion Functions | ⬜ Not Started |
| 13 | Conditional Expressions | ⬜ Not Started |
| 14 | Joins | ⬜ Not Started |
| 15 | Subqueries | ⬜ Not Started |
| 16 | Set Operators | ⬜ Not Started |
| 17 | Constraints and Keys | ⬜ Not Started |
| 18 | Relationships and Normalization | ⬜ Not Started |
| 19 | Views | ⬜ Not Started |
| 20 | Indexes | ⬜ Not Started |
| 21 | Stored Procedures | ⬜ Not Started |
| 22 | User-Defined Functions | ⬜ Not Started |
| 23 | Triggers | ⬜ Not Started |
| 24 | Transactions | ⬜ Not Started |
| 25 | Variables and Control Flow | ⬜ Not Started |
| 26 | Temporary Tables and CTEs | ⬜ Not Started |
| 27 | Window Functions | ⬜ Not Started |
| 28 | Advanced Querying | ⬜ Not Started |
| 29 | Database Security | ⬜ Not Started |
| 30 | Performance and Optimization | ⬜ Not Started |
| 31 | Backup and Recovery | ⬜ Not Started |

**Progress:** 0 / 32 chapters completed.

---

## Chapter Structure

Each chapter follows a consistent structure:

```text
chapter-folder/
│
├── README.md       # Chapter overview and learning objectives
├── notes.md        # Detailed explanations and concepts
├── queries.sql     # Practical SQL examples
├── exercises.sql  # Practice questions
└── solutions.sql   # Solutions with explanations
```

### File Description

| File | Description |
|---|---|
| `README.md` | Chapter introduction, objectives, and topics |
| `notes.md` | Beginner-friendly theoretical notes |
| `queries.sql` | Executable SQL examples |
| `exercises.sql` | Questions for independent practice |
| `solutions.sql` | Answers and explanations |

---

## Learning Methodology

Each chapter follows this learning process:

1. **Understand:** Learn the concept through simple explanations.
2. **Explore:** Study syntax, definitions, and examples.
3. **Practice:** Execute SQL queries in Azure SQL Database.
4. **Solve:** Attempt exercises without looking at solutions.
5. **Review:** Compare solutions and understand mistakes.
6. **Commit:** Save completed chapter materials to GitHub.

---

## Database Learning Environment

This repository currently uses Azure SQL Database for learning and practical SQL execution.

**Database:** `db_learning_dev`

**Database platform:** Microsoft Azure SQL Database

**SQL client:** SQL Server Management Studio (SSMS)

All practical queries are intended for Microsoft SQL Server / Azure SQL Database using T-SQL syntax.

---

## Git Workflow

The repository is maintained chapter by chapter.

Only the chapter currently being studied is added to GitHub. Future chapter folders can remain locally without being committed.

Example: committing Chapter 01.

```bash
git add 01-database-fundamentals/

git commit -m "Add chapter 01 database fundamentals"

git push origin main
```

This keeps the GitHub repository organized and makes learning progress easy to track.

---

## Practice and Mini Projects

The repository also includes separate sections for additional SQL practice.

- **Beginner Practice:** Basic queries, filtering, sorting, and aggregation.
- **Intermediate Practice:** Joins, subqueries, grouping, and data manipulation.
- **Advanced Practice:** CTEs, window functions, optimization, and complex queries.
- **Mini Projects:** Practical database problems that combine multiple SQL concepts.

---

## Learning Resources

- [Microsoft SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Microsoft T-SQL Reference](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
- [Azure SQL Documentation](https://learn.microsoft.com/en-us/azure/azure-sql/)
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/)

---

## License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author

**SQL Server Learning Repository**

A personal learning project focused on building strong SQL and database development skills through consistent practice and practical implementation.

---

*Learn consistently. Practice regularly. Build strong database fundamentals.*