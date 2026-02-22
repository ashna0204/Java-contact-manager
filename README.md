# Java SQLite Contact Manager

A lightweight **console-based contact group manager** built using **Java + SQLite (JDBC)**.
This project demonstrates how Java applications interact with a local database without using frameworks.

---

## Features

* Basic CRUD operations (Insert, Select, Delete)
* SQLite integration using JDBC
* Clean layered structure (Controller + Model + Utility)
* Reusable SQL abstraction class

---

## How It Works

### 🔹 ContactGroupController

Handles all business logic:

* Add contact groups
* Delete groups
* Fetch all groups

Includes a `main()` method for quick testing.

---

### 🔹 ContactGroupItem

A simple POJO model.

This class acts as a **data model / transfer object** and represents a single row in the `ContactGroups` table.

---

### 🔹 SQLAccess (Core of Project)

A reusable JDBC helper class that:

* Loads SQLite driver dynamically
* Opens and closes database connections
* Executes SELECT queries
* Executes INSERT/UPDATE/DELETE queries

Acts as a small data access layer for the project.

---

### 🔹 ConnectSQLite

A raw JDBC example without abstraction.
Useful for understanding how SQLite works directly with JDBC.

---

## Database Schema

### Tables Used

```sql
CREATE TABLE ContactGroups (
    cgid TEXT,
    cgname TEXT
);

CREATE TABLE Contacts (
    cid TEXT,
    cname TEXT,
    caddr_one TEXT,
    caddr_two TEXT,
    cgid TEXT
);
```

---

### Sample Data

```sql
INSERT INTO ContactGroups VALUES ("FRE", "FRIENDS");
INSERT INTO ContactGroups VALUES ("REL", "RELATIVES");
INSERT INTO ContactGroups VALUES ("OTH", "OTHERS");

INSERT INTO Contacts VALUES (
  "RAJ1",
  "Rajesh C R",
  "Whatever House, XV 202",
  "Details...",
  "FRE"
);

INSERT INTO Contacts VALUES (
  "BUSH",
  "George Bush",
  "Whatever House, XVII 303",
  "White House",
  "OTH"
);
```

---

## Dependency

SQLite JDBC Driver:

```
Libraries/sqlite-jdbc-3.51.2.0.jar
```

Download (if missing):
👉 [https://github.com/xerial/sqlite-jdbc](https://github.com/xerial/sqlite-jdbc)

---

##  Run the Project

### Compile

**Linux / macOS**

```bash
javac -cp ".:Libraries/sqlite-jdbc-3.51.2.0.jar" src/*.java
```

**Windows**

```bash
javac -cp ".;Libraries/sqlite-jdbc-3.51.2.0.jar" src/*.java
```

---

### Run Controller Demo

```bash
java -cp ".:Libraries/sqlite-jdbc-3.51.2.0.jar:src" ContactGroupController
```

---

### Run Raw JDBC Example

```bash
java -cp ".:Libraries/sqlite-jdbc-3.51.2.0.jar:src" ConnectSQLite
```

---
