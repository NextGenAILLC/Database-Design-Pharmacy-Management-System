# CLAUDE.md - Pharmacy Management System Database

## Project Overview

This is an academic database design project for **CS6360 - Database Design** (University of Texas at Dallas, Fall 2017). It demonstrates the complete design, normalization, and implementation of a comprehensive database management system for a modern pharmacy.

**Team 23:**
- Rahul Nalawade (rsn170330)
- Ishan Sharma (ixs171130)

## Repository Structure

```
Database-Design-Pharmacy-Management-System/
├── CS6360.002-Team23-DB-Creation.sql       # Complete Oracle SQL DDL schema
├── CS6360.002-Team23-FunctionalDependencies.txt  # Normalization documentation
├── CS6360.002-Team23-PharmacyManagementSystem.pdf  # Final project report
├── README.md                                # Project overview
├── CLAUDE.md                                # This file
├── Assignments/                             # Course assignments (5 total)
│   ├── Assignment 01/                       # ER/EER Diagrams
│   ├── Assignment 02/                       # SQL Queries and DDL
│   ├── Assignment 03/                       # Relational Algebra
│   ├── Assignment 04/                       # Functional Dependencies
│   └── Assignment 05/                       # Indexing and B+ Trees
├── Img/                                     # ER diagrams and visual assets
│   ├── ER Diagram P Final.png              # Final ER diagram with data types
│   └── *.dia                               # Dia diagram source files
├── Report/                                  # Project report drafts and finals
└── Prof/                                    # Professor-provided materials
```

## Database Schema

### Tables (13 total)

The database is in **BCNF (Boyce-Codd Normal Form)** with the following tables:

| Table | Primary Key | Description |
|-------|-------------|-------------|
| Customer | SSN | Patient/customer information with insurance |
| Prescription | Prescription ID | Doctor-issued prescriptions |
| Prescribed Drugs | (Prescription ID, Drug Name) | Drugs in a prescription |
| Order | Order ID | Fulfilled prescription orders |
| Ordered Drugs | (Order ID, Drug Name, Batch Number) | Drugs dispensed per order |
| Insurance | Insurance ID | Insurance provider details |
| Employee | ID | Pharmacy staff (pharmacists, technicians) |
| Medicine | (Drug Name, Batch Number) | Drug inventory with batch tracking |
| Bill | (Order ID, CustomerSSN) | Billing with customer/insurance payments |
| Disposed Drugs | (Drug Name, Batch Number) | Expired/damaged medications |
| Notification | ID | System notifications |
| Employee_Notification | (EmployeeID, NotificationID) | Junction: employee-notification |
| Employee_Disposed Drugs | (EmployeeID, Drug Name, Batch Number, Disposal Date) | Junction: disposal authorization |

### Key Relationships

- **Customer** has many **Prescriptions** (1:N)
- **Prescription** contains many **Prescribed Drugs** (1:N with CASCADE DELETE)
- **Order** fulfills a **Prescription** and contains **Ordered Drugs**
- **Medicine** inventory tracked by (Drug Name, Batch Number) composite key
- **Employee** prepares orders and authorizes drug disposal
- **Bill** tracks split payments (customer + insurance)

## SQL Conventions

### Database Platform
- **Oracle SQL Developer** compatible syntax
- Uses `number(n)` for numeric types, `char(n)` for strings, `date` for temporal

### Naming Conventions
- **Tables:** Pascal case with spaces (`Prescribed Drugs`, `Ordered Drugs`)
- **Columns:** Pascal case with spaces (`Insurance ID`, `Prescribed Date`)
- **Constraints:** Descriptive names (`insures`, `holds`, `prepares`, `consists of`)
- **Indexes:** Format `TableName_ColumnName`

### Data Types Used
- `number(10)` - IDs, SSNs, phone numbers
- `number(5)` - Employee IDs
- `number(4)` - Monetary amounts, salaries
- `number(2)` - Small prices
- `char(255)` - Names, drug names, roles
- `char(1000)` - Addresses
- `char(1)` - Gender (M/F)
- `date` - All temporal data

### Constraint Patterns
```sql
-- Foreign key with CASCADE DELETE (for dependent records)
ALTER TABLE Prescribed Drugs ADD CONSTRAINT consists of
    FOREIGN KEY (Prescription ID) REFERENCES Prescription (Prescription ID) ON DELETE Cascade;

-- Foreign key with SET NULL (for optional relationships)
ALTER TABLE Customer ADD CONSTRAINT insures
    FOREIGN KEY (Insurance ID) REFERENCES Insurance (Insurance ID) ON DELETE Set null;

-- Simple foreign key (no action on delete)
ALTER TABLE Prescription ADD CONSTRAINT holds
    FOREIGN KEY (SSN) REFERENCES Customer (SSN);
```

## Functional Dependencies

All tables satisfy BCNF. Key functional dependencies:

```
Customer: SSN -> First Name, Last Name, Phone, Gender, Address, Date of Birth, Insurance ID
Prescription: Prescription ID -> SSN, Doctor ID, Prescribed Date
Medicine: Drug Name, Batch Number -> Medicine Type, Manufacturer, Stock Quantity, Expiry Date, Price
Order: Order ID -> Prescription ID, Employee ID, Order Date
Bill: Order ID, CustomerSSN -> Total Amount, Customer Payment, Insurance Payment
```

Junction tables (Employee_Notification, Employee_Disposed Drugs) have all-key dependencies.

## Key Files for AI Assistants

### Primary Files
| File | Purpose |
|------|---------|
| `CS6360.002-Team23-DB-Creation.sql` | Complete database schema - edit for schema changes |
| `CS6360.002-Team23-FunctionalDependencies.txt` | Normalization docs - update if schema changes |
| `Img/ER Diagram P Final.png` | Visual ER diagram reference |

### Documentation
| File | Purpose |
|------|---------|
| `README.md` | Public project overview |
| `Report/CS6360.002-Team23-PharmacyManagementSystem.pdf` | Full project documentation |

## Development Guidelines

### When Modifying the Schema
1. Update `CS6360.002-Team23-DB-Creation.sql` with new DDL
2. Update `CS6360.002-Team23-FunctionalDependencies.txt` with new FDs
3. Ensure new tables maintain BCNF normalization
4. Add appropriate CASCADE/SET NULL constraints for referential integrity

### Naming New Elements
- Follow existing Pascal case with spaces convention
- Use descriptive constraint names (verb phrases: `holds`, `prepares`, `contains`)
- Composite keys for junction/associative tables

### Testing SQL
- SQL is written for Oracle SQL Developer
- Use `DROP TABLE if exists` before CREATE for idempotency
- Define tables before their dependents (Insurance before Customer, etc.)

## Business Domain Context

The system models a pharmacy with:
- **Customers** who have prescriptions and insurance
- **Prescriptions** written by doctors containing specific drugs
- **Orders** that fulfill prescriptions, dispensed by employees
- **Inventory** (Medicine) tracked by drug name and batch number
- **Billing** split between customer payment and insurance coverage
- **Drug disposal** for expired/damaged medications with employee authorization
- **Notifications** for employee alerts

## Important Notes

1. **Academic Project:** This is coursework, not production code
2. **Oracle-Specific:** SQL syntax targets Oracle SQL Developer
3. **Column Names with Spaces:** The schema uses spaces in identifiers (e.g., `Drug Name`) - requires quoting in some SQL contexts
4. **No Sample Data:** The SQL file contains only DDL (schema), no DML (data)
5. **Diagrams:** The `.dia` files in `Img/` can be edited with the Dia diagram editor
