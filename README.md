# Library Management System

A Python-based library management system built using Object-Oriented Programming (OOP) principles with Excel-based data persistence.

## Features
- Manage library members
- Add, search, and display books
- Borrow and return books with availability tracking
- Persistent data storage using Excel files
- Automatically loads existing data at runtime
- Track loan history and popular books

## Tech Stack
- Python 3
- Object-Oriented Programming (OOP)
- pandas, openpyxl
- Excel (.xlsx) as data storage
- Console-based user interface

## OOP Concepts Applied
- Encapsulation through class-based design
- Inheritance using an abstract `Publication` base class
- Polymorphism via shared `display()` methods

## How to Run
```bash
pip install pandas openpyxl
python main.py
