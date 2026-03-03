This repository contains a comprehensive SQL script designed to manage employee and organizational data. It demonstrates the lifecycle of a database, including creation, table relationships, schema modifications, and cleanup operations.
Tables & Relationships--
departments_info: Stores unique department names.
locations: Manages office or branch locations.
employees: The central entity containing staff details, linked via foreign keys to both departments and locations.

Key Features
Constraints: Implementation of PRIMARY KEY, FOREIGN KEY, UNIQUE, and CHECK constraints to ensure data integrity.
Data Types: Utilization of ENUM for gender, DECIMAL for precise salary figures, and DATE with default values.
Auto-Increment: The location_id field automatically generates unique identifiers.

Operations Covered--
The file provides a step-by-step walkthrough of common SQL tasks:

Schema Definition: Creating databases and tables from scratch.
Table Modification (ALTER):
Adding new columns (e.g., email).
Modifying existing data types (e.g., expanding the designation character limit).
Dropping unnecessary columns (e.g., age).
Renaming columns for better clarity (e.g., hire_date to date_of_joining).
Refactoring: Renaming entire tables to follow pluralization or descriptive naming conventions.
Cleanup: Commands for truncating data and dropping tables/databases to reset the environment.
