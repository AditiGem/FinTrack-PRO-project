FinTrack Pro is a command-line based personal finance management system developed using Python, SQLite, and SQLAlchemy ORM.
The project helps users manage daily expenses, organize spending by categories, monitor monthly budgets, and generate analytical reports using SQL.

This project focuses on practical database handling, ORM concepts, and structured application design, making it suitable for academic submission and interview discussion.

Project Objectives

The main objectives of this project are:

To understand ORM-based database interaction using SQLAlchemy

To work with SQLite for persistent data storage

To implement complete CRUD operations

To use raw SQL queries for analytical reporting

To design a modular and menu-driven CLI application

To build an interview-oriented finance management project

Technologies Used

The following technologies are used in this project:

Python

SQLite Database

SQLAlchemy ORM

Raw SQL Queries

Command Line Interface (CLI)

Key Features

FinTrack Pro provides the following features:
Add and manage expense categories
Add, update, and delete expense records
Search expenses based on date
View category-wise expense analytics
Set monthly budget limits
Receive alerts when monthly spending exceeds the budget
Store data persistently using SQLite

Database Design

The project uses four main tables:
Categories – stores different expense categories
Expenses – stores individual expense records
Subscriptions – stores recurring expenses
Budgets – stores monthly budget limits
A one-to-many relationship is implemented where one category can have multiple expenses.
Foreign keys are used to maintain data consistency between tables.

Application Workflow

The application runs in a continuous loop using a command-line menu.
Users can select different options to perform operations such as adding expenses, generating reports, or checking budget limits.
The program continues running until the user chooses to exit.

Learning Outcomes

Through this project, the following concepts were learned:
ORM concepts and relational mapping
Use of foreign keys and relationships
SQL joins and aggregation
Combining ORM and raw SQL in a single application
Designing user-friendly CLI-based applications

Future Enhancements

Possible improvements to the project include:
Exporting expense data to CSV files
Adding user authentication
Developing a web interface using Flask
Integrating graphical charts and reports

Conclusion

FinTrack Pro demonstrates a practical implementation of Python database programming using both ORM and SQL.
The project shows how real-world finance tracking problems can be solved using structured data storage and analytics, making it a strong addition to academic submissions and GitHub portfolios.
