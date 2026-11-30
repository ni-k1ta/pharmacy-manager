# Pharmacy Manager

[![Release](https://img.shields.io/github/v/release/ni-k1ta/pharmacy-manager)](https://github.com/ni-k1ta/pharmacy-manager/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![.NET Framework 4.8](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?logo=dotnet&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A WPF desktop application for managing a pharmacy database: medications, warehouses, manufacturers, providers, purchases and sales, backed by SQL Server LocalDB.

> School project. This repository contains the compiled application only.

## Features

- Medication catalog: name, category, dosage form, manufacturer, warehouse, stock count, price, expiration date, prescription requirement and description.
- Reference tables: categories, dosage forms, manufacturers (country, license), providers, warehouses.
- Purchases from providers and sales, each linked to a list of medications and quantities.
- Search and sorting across all tables.
- Inline editing in data grids with validation.
- Import from and export to CSV ([CsvHelper](https://joshclose.github.io/CsvHelper/)).

## Requirements

- Windows 10 or 11
- .NET Framework 4.8 (included in current Windows versions)
- [SQL Server Express LocalDB](https://learn.microsoft.com/sql/database-engine/configure-windows/sql-server-express-localdb) (`MSSQLLocalDB` instance)

## Installation

Download the archive from the [latest release](https://github.com/ni-k1ta/pharmacy-manager/releases/latest), extract it and run `Pharmacy.exe`.

The database file `Database\Pharmacy.mdf` is attached automatically via `(LocalDB)\MSSQLLocalDB`; keep the `Database` folder next to the executable.

## Database schema

| Table | Purpose |
| --- | --- |
| `Medications` | Medication catalog |
| `Categories`, `Medication_forms` | Reference data |
| `Manufacturers`, `Providers`, `Warehouses` | Reference data |
| `Purchases`, `Purchased_medications` | Purchases and their line items |
| `Sales`, `Sold_medications` | Sales and their line items |

## License

[MIT](LICENSE)
