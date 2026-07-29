# Pharmacy Management System Database

> **CS6360 - Database Design** | University of Texas at Dallas | Fall 2017

A comprehensive database management system for a modern pharmacy, demonstrating complete design, normalization, and implementation from conceptual modeling through BCNF-normalized Oracle SQL schema.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Database Schema](#database-schema)
- [Entity Relationships](#entity-relationships)
- [Functional Dependencies](#functional-dependencies)
- [SQL Reference](#sql-reference)
- [Business Domain](#business-domain)
- [Development Guide](#development-guide)
- [Quick Reference](#quick-reference)

---

## Project Overview

### Team 23
| Name | NetID | GitHub |
|------|-------|--------|
| Rahul Nalawade | rsn170330 | [@rahul1947](https://github.com/rahul1947) |
| Ishan Sharma | ixs171130 | [@ishansharma](https://github.com/ishansharma) |

### Project Deliverables
- **ER/EER Diagrams** - Conceptual database modeling
- **Relational Schema** - Logical design with normalization
- **Oracle SQL DDL** - Physical implementation
- **Functional Dependencies** - BCNF verification
- **Documentation** - Complete project report

---

## Repository Structure

```
Database-Design-Pharmacy-Management-System/
│
├── CS6360.002-Team23-DB-Creation.sql          # Oracle SQL DDL (complete schema)
├── CS6360.002-Team23-FunctionalDependencies.txt   # Normalization documentation
├── CS6360.002-Team23-PharmacyManagementSystem.pdf # Final project report
├── README.md                                   # Project overview
├── CLAUDE.md                                   # This documentation
│
├── Assignments/                                # Course assignments
│   ├── Assignment 01/                          # ER/EER Diagrams
│   ├── Assignment 02/                          # SQL Queries & DDL
│   ├── Assignment 03/                          # Relational Algebra
│   ├── Assignment 04/                          # Functional Dependencies
│   └── Assignment 05/                          # Indexing & B+ Trees
│
├── Img/                                        # Visual assets
│   ├── ER Diagram P Final.png                  # Final ER diagram (with data types)
│   ├── ER Diagram V2-1.png                     # Version iterations
│   ├── ER Diagram V3.png
│   └── *.dia                                   # Dia editor source files
│
├── Report/                                     # Documentation drafts
│   ├── CS6360.002-Team23-PharmacyManagementSystem.pdf
│   ├── CS6360.002-Team23-PharmacyManagementSystem.docx
│   └── Project Report - Draft*.docx/pdf
│
└── Prof/                                       # Course materials
    ├── Final-Project.pdf                       # Requirements
    └── 6360-FinalProjectIdeas.pdf              # Guidelines
```

---

## Database Schema

### Overview

| Metric | Value |
|--------|-------|
| **Total Tables** | 13 |
| **Normal Form** | BCNF (Boyce-Codd) |
| **Platform** | Oracle SQL Developer |
| **Junction Tables** | 2 |

### Table Definitions

#### Core Entities

| Table | Primary Key | Attributes | Description |
|-------|-------------|------------|-------------|
| **Customer** | `SSN` | First Name, Last Name, Phone, Gender, Address, DOB, Insurance ID | Patient records |
| **Employee** | `ID` | SSN, License, Name, Dates, Role, Salary, Phone, DOB | Pharmacy staff |
| **Insurance** | `Insurance ID` | Company Name, Start/End Date, Co-Insurance | Insurance providers |
| **Medicine** | `(Drug Name, Batch Number)` | Type, Manufacturer, Stock, Expiry, Price | Drug inventory |
| **Notification** | `ID` | Message, Type | System alerts |

#### Transaction Entities

| Table | Primary Key | Attributes | Description |
|-------|-------------|------------|-------------|
| **Prescription** | `Prescription ID` | SSN, Doctor ID, Date | Doctor orders |
| **Order** | `Order ID` | Prescription ID, Employee ID, Date | Fulfilled prescriptions |
| **Bill** | `(Order ID, CustomerSSN)` | Total, Customer Payment, Insurance Payment | Payment records |

#### Associative Entities

| Table | Primary Key | Description |
|-------|-------------|-------------|
| **Prescribed Drugs** | `(Prescription ID, Drug Name)` | Drugs per prescription |
| **Ordered Drugs** | `(Order ID, Drug Name, Batch Number)` | Drugs per order |
| **Disposed Drugs** | `(Drug Name, Batch Number)` | Expired/damaged inventory |
| **Employee_Notification** | `(EmployeeID, NotificationID)` | Notification recipients |
| **Employee_Disposed Drugs** | `(EmployeeID, Drug Name, Batch Number, Disposal Date)` | Disposal authorization |

---

## Entity Relationships

### Relationship Diagram

```
┌──────────────┐       insures        ┌──────────────┐
│  Insurance   │◄─────────────────────│   Customer   │
└──────────────┘                      └──────┬───────┘
                                             │ holds
                                             ▼
┌──────────────┐       prepares       ┌──────────────┐       consists of      ┌────────────────┐
│   Employee   │─────────────────────►│ Prescription │◄──────────────────────►│ Prescribed     │
└──────┬───────┘                      └──────┬───────┘                        │ Drugs          │
       │                                     │ uses                           └────────────────┘
       │                                     ▼
       │                              ┌──────────────┐       contains         ┌────────────────┐
       └─────────────────────────────►│    Order     │◄──────────────────────►│ Ordered Drugs  │
                                      └──────┬───────┘                        └───────┬────────┘
                                             │ makes                                  │ fulfilled from
                                             ▼                                        ▼
                                      ┌──────────────┐                        ┌────────────────┐
                                      │     Bill     │                        │    Medicine    │
                                      └──────────────┘                        └───────┬────────┘
                                                                                      │ disposed
                                                                                      ▼
                                                                              ┌────────────────┐
                                                                              │ Disposed Drugs │
                                                                              └────────────────┘
```

### Cardinality Summary

| Relationship | Type | Constraint |
|--------------|------|------------|
| Insurance → Customer | 1:N | SET NULL on delete |
| Customer → Prescription | 1:N | Required |
| Prescription → Prescribed Drugs | 1:N | CASCADE delete |
| Prescription → Order | 1:1 | Required |
| Order → Ordered Drugs | 1:N | CASCADE delete |
| Employee → Order | 1:N | Required |
| Medicine → Ordered Drugs | 1:N | Required |
| Medicine → Disposed Drugs | 1:1 | Required |
| Employee ↔ Notification | M:N | CASCADE delete |
| Employee ↔ Disposed Drugs | M:N | Required |

---

## Functional Dependencies

All tables satisfy **BCNF** (Boyce-Codd Normal Form).

### Primary Entity FDs

```sql
-- Customer
SSN → First Name, Last Name, Phone, Gender, Address, Date of Birth, Insurance ID

-- Employee
ID → SSN, License, First Name, Last Name, Start Date, End Date, Role, Salary, Phone, DOB

-- Insurance
Insurance ID → Company Name, Start Date, End Date, Co-Insurance

-- Medicine
Drug Name, Batch Number → Medicine Type, Manufacturer, Stock Quantity, Expiry Date, Price

-- Notification
ID → Message, Type
```

### Transaction Entity FDs

```sql
-- Prescription
Prescription ID → SSN, Doctor ID, Prescribed Date

-- Order
Order ID → Prescription ID, Employee ID, Order Date

-- Bill
Order ID, CustomerSSN → Total Amount, Customer Payment, Insurance Payment
```

### Composite Key FDs

```sql
-- Prescribed Drugs
Prescription ID, Drug Name → Prescribed Quantity, Refill Limit

-- Ordered Drugs
Order ID, Drug Name, Batch Number → Ordered Quantity, Price

-- Disposed Drugs
Drug Name, Batch Number → Quantity, Company

-- Junction Tables (All Keys)
Employee_Notification: (EmployeeID, NotificationID) → ∅
Employee_Disposed Drugs: (EmployeeID, Drug Name, Batch Number, Disposal Date) → ∅
```

---

## SQL Reference

### Data Types

| Type | Usage | Example |
|------|-------|---------|
| `number(10)` | IDs, SSN, Phone | `SSN number(10)` |
| `number(5)` | Employee IDs | `ID number(5)` |
| `number(4)` | Money, Salary | `Salary number(4)` |
| `number(2)` | Small amounts | `Price number(2)` |
| `char(255)` | Names, Roles | `Drug Name char(255)` |
| `char(1000)` | Addresses | `Address char(1000)` |
| `char(1)` | Gender | `Gender char(1)` |
| `date` | All dates | `Expiry Date date` |

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Tables | Pascal Case + Spaces | `Prescribed Drugs` |
| Columns | Pascal Case + Spaces | `Insurance ID` |
| Constraints | Verb Phrases | `consists of`, `prepares` |
| Indexes | `Table_Column` | `Insurance_Company Name` |

### Constraint Patterns

```sql
-- CASCADE DELETE (dependent records)
ALTER TABLE Prescribed Drugs ADD CONSTRAINT consists of
    FOREIGN KEY (Prescription ID) 
    REFERENCES Prescription (Prescription ID) ON DELETE Cascade;

-- SET NULL (optional relationships)
ALTER TABLE Customer ADD CONSTRAINT insures
    FOREIGN KEY (Insurance ID) 
    REFERENCES Insurance (Insurance ID) ON DELETE Set null;

-- NO ACTION (required relationships)
ALTER TABLE Prescription ADD CONSTRAINT holds
    FOREIGN KEY (SSN) REFERENCES Customer (SSN);

-- Composite foreign key
ALTER TABLE Ordered Drugs ADD CONSTRAINT Fulfilled From 
    FOREIGN KEY (Drug Name, Batch Number) 
    REFERENCES Medicine (Drug Name, Batch Number);
```

### Index

```sql
CREATE INDEX Insurance_Company Name ON Insurance (Company Name);
```

---

## Business Domain

### System Scope

The pharmacy management system models these core operations:

| Domain | Description |
|--------|-------------|
| **Customer Management** | Patient registration, contact info, insurance linkage |
| **Prescription Processing** | Doctor orders with drug details and refill limits |
| **Order Fulfillment** | Employee-prepared orders from prescriptions |
| **Inventory Control** | Medicine tracking by drug name and batch number |
| **Billing** | Split payments between customer and insurance |
| **Drug Disposal** | Tracking expired/damaged medications |
| **Notifications** | Employee alert system |

### Workflow

```
1. Customer registers → Links to Insurance
2. Doctor issues Prescription → Contains Prescribed Drugs
3. Employee creates Order → Uses Prescription
4. Order contains Ordered Drugs → Fulfilled from Medicine inventory
5. Bill generated → Split between Customer and Insurance payments
6. Expired Medicine → Moved to Disposed Drugs → Employee authorizes
```

---

## Development Guide

### Modifying the Schema

1. **Update DDL** - Edit `CS6360.002-Team23-DB-Creation.sql`
2. **Update FDs** - Edit `CS6360.002-Team23-FunctionalDependencies.txt`
3. **Verify BCNF** - Ensure no transitive dependencies
4. **Add Constraints** - Choose appropriate CASCADE/SET NULL rules

### Table Creation Order

Due to foreign key dependencies, create tables in this order:

```
1. Insurance
2. Customer (references Insurance)
3. Employee
4. Prescription (references Customer)
5. Prescribed Drugs (references Prescription)
6. Order (references Prescription, Employee)
7. Medicine
8. Ordered Drugs (references Order, Medicine)
9. Bill (references Order, Customer)
10. Disposed Drugs (references Medicine)
11. Notification
12. Employee_Notification (references Employee, Notification)
13. Employee_Disposed Drugs (references Employee, Disposed Drugs)
```

### Testing

- Target platform: **Oracle SQL Developer**
- Use `DROP TABLE if exists` for idempotency
- Schema only (DDL) - no sample data included

---

## Quick Reference

### Key Files

| File | Purpose |
|------|---------|
| `CS6360.002-Team23-DB-Creation.sql` | Complete Oracle SQL schema |
| `CS6360.002-Team23-FunctionalDependencies.txt` | BCNF verification |
| `Img/ER Diagram P Final.png` | Visual schema reference |
| `Report/*.pdf` | Full documentation |

### Important Notes

| Note | Detail |
|------|--------|
| **Academic Project** | Coursework demonstration, not production code |
| **Oracle Syntax** | Written for Oracle SQL Developer |
| **Spaced Identifiers** | Column/table names contain spaces (quote in some contexts) |
| **Schema Only** | DDL only, no DML/sample data |
| **Diagram Editor** | `.dia` files editable with Dia application |

---

## License

Academic project - University of Texas at Dallas, CS6360 Database Design, Fall 2017.

---

*Documentation generated for AI assistant guidance and Vercel deployment.*
