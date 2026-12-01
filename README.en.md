# Biblioteca — Library Management System

[![Java CI](https://github.com/Lennox-code-cell/biblioteca/actions/workflows/java-ci.yml/badge.svg)](https://github.com/Lennox-code-cell/biblioteca/actions/workflows/java-ci.yml)
![Java 25](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[Versão em português](README.md)

A **Java + Swing + MySQL** desktop application for managing a library's catalog, members and loans: book and copy registration, loans and returns, automatic overdue detection, and reports by date range.

![Loans screen](docs/screenshots/emprestimos.png)

## What this project demonstrates

- **Layered architecture** (View → Controller → DAO → database), inspired by MVC and the DAO pattern, with clear separation of responsibilities.
- **Plain JDBC** with `PreparedStatement` and **transactions** (`commit`/`rollback`) for operations that change more than one table, such as loans and returns.
- **Relational modeling** with foreign keys, `UNIQUE` and `CHECK` constraints, and indexes for report queries.
- **Responsive UI**: database calls run off the Swing event thread, so the screen never freezes.
- **Domain validation**, such as Brazilian CPF and ISBN, covered by unit tests.
- **Automated tests** with JUnit 5 and **continuous integration** with GitHub Actions on every push and pull request.
- **Safe configuration**: credentials come from environment variables, never from source code.

## Features

| Module | What it does |
|---|---|
| Authors and categories | Create, edit and delete |
| Books | Registration with validated ISBN, author, category, publisher and year |
| Copies | Tracks each physical copy and its status (available, on loan) |
| Members | Registration with validated CPF and active/inactive status |
| Loans | Lending, returns and visual highlighting of overdue loans |
| Reports | Filter by date range and status, with record count |

In the screenshots below, the database was populated with about a thousand authors and 10,000 copies imported from the open [Open Library](https://openlibrary.org) catalog, to test the system with a realistic data volume.

## Screenshots

| Reports by date range | Book catalog |
|---|---|
| ![Reports](docs/screenshots/relatorios.png) | ![Books](docs/screenshots/livros.png) |

| Copies and status |
|---|
| ![Copies](docs/screenshots/exemplares.png) |

## Technology stack

| Technology | Purpose |
|---|---|
| Java 25 | Language and platform |
| Swing + FlatLaf | Desktop UI |
| JDBC | Database access |
| MySQL 8.0.16+ | Database |
| Maven | Dependencies and build |
| JUnit 5 | Automated tests |
| GitHub Actions | Continuous integration |

## Code structure

```text
src/main/java/br/com/biblioteca/
├── model/        domain entities (Livro, Exemplar, Emprestimo...)
├── view/         Swing screens and components
├── controller/   validation and use cases
├── dao/          JDBC persistence and queries
├── connection/   connection configuration
└── util/         helper validation (CPF, ISBN)
```

More details in [docs/architecture.md](docs/architecture.md) and [docs/database.md](docs/database.md) (in Portuguese).

## Running it

**Requirements:** JDK 25+, Maven 3.9+ and MySQL 8.0.16+.

1. **Clone the project**

   ```bash
   git clone https://github.com/Lennox-code-cell/biblioteca.git
   cd biblioteca
   ```

2. **Create the database.** The script creates the `biblioteca` database and its tables (no demo data). If the database already exists with data, back it up first and see [docs/database.md](docs/database.md).

   ```bash
   mysql -u YOUR_USER -p < sql/biblioteca.sql
   ```

3. **Set credentials** as environment variables:

   | Variable | Required | Description |
   |---|:---:|---|
   | `DB_USER` | Yes | MySQL username |
   | `DB_PASSWORD` | Yes | MySQL password |
   | `DB_URL` | No | Default: `jdbc:mysql://127.0.0.1:3306/biblioteca` |

   PowerShell example (the password is prompted, not typed into the command):

   ```powershell
   $env:DB_USER = "biblioteca_app"
   $secure = Read-Host "MySQL password" -AsSecureString
   $env:DB_PASSWORD = [System.Net.NetworkCredential]::new("", $secure).Password
   ```

4. **Run the tests and the app**

   ```bash
   mvn clean test
   mvn exec:java -Dexec.mainClass=br.com.biblioteca.Main
   ```

   On Windows you can also use `build.cmd` and `run.bat`.

## Next steps

- Docker Compose setup (MySQL + demo data) to run with a single command.
- More integration tests for the DAO layer.
- Report export to PDF/CSV.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
