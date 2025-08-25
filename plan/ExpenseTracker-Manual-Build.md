# Personal Expense Tracker – Manual Build Guide (No Maven)

## 1. Project Synopsis
A minimal **Java + Swing + JDBC + MySQL** desktop application that performs CRUD on an `expenses` table while demonstrating packages, interfaces, inheritance, validation, and custom exception handling. The guide walks you from blank folder to a running `.jar` **without** using Maven/Gradle.

---
## 2. Prerequisites
| Tool | Version | Download |
|------|---------|----------|
| JDK 8 or newer | 8-21 | https://jdk.java.net/ |
| MySQL Server   | 5.7-8.x | https://dev.mysql.com/downloads/ |
| MySQL Connector/J driver | 8.3.x JAR | `mysql-connector-j-8.3.0.jar` |
| (Optional) JFreeChart | 1.5.3 JAR | `jfreechart-1.5.3.jar` |

> Copy external JARs into a local `lib/` folder inside the project root.

---
## 3. Database Setup
```sql
CREATE DATABASE expense_tracker;
USE expense_tracker;

CREATE TABLE expenses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    amount DECIMAL(10,2)      NOT NULL CHECK (amount>0),
    description VARCHAR(120)  NOT NULL,
    category    VARCHAR(40)   NOT NULL,
    expense_date DATE         NOT NULL,
    created_at   TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);
```

---
## 4. Directory Layout
```
ExpenseTracker/
├─ lib/                    ← 3rd-party JARs (MySQL driver, JFreeChart)
├─ src/
│  └─ com/
│      └─ expense/
│          ├─ model/       BaseEntity.java, Expense.java
│          ├─ dao/         ExpenseDAO.java, ExpenseDAOImpl.java
│          ├─ service/     ValidationService.java, ExpenseService.java
│          ├─ gui/         BaseFrame.java, MainFrame.java, ExpenseForm.java, ExpenseTable.java
│          ├─ util/        DB.java
│          ├─ exception/   ValidationException.java, DAOException.java
│          └─ Main.java
└─ build/                  ← compiled .class files (created later)
```

---
## 5. Core Source Files (abbreviated)
### 5.1 `DB.java`
```java
package com.expense.util;
import java.sql.*;
public final class DB {
    private static final String URL  = "jdbc:mysql://localhost:3306/expense_tracker";
    private static final String USER = "root";
    private static final String PWD  = "root";
    static { try { Class.forName("com.mysql.cj.jdbc.Driver"); } catch (ClassNotFoundException e) { e.printStackTrace(); }}
    public static Connection get() throws SQLException { return DriverManager.getConnection(URL, USER, PWD); }
}
```
### 5.2 `ExpenseDAO.java`
```java
package com.expense.dao;
import java.util.*; import com.expense.model.Expense; import com.expense.exception.DAOException;
public interface ExpenseDAO {
    void insert(Expense e) throws DAOException;
    List<Expense> findAll() throws DAOException;
    void update(Expense e) throws DAOException;
    void delete(int id)   throws DAOException;
}
```
*(Full source for every class is included in `src/` of the downloadable project.)*

---
## 6. Manual Compilation & Run
### 6.1 Compile
```bash
# From project root (ExpenseTracker)
mkdir -p build
javac -d build -cp "lib/*" $(find src -name "*.java")
```
*Windows PowerShell*
```powershell
md build
javac -d build -cp "lib/*" (Get-ChildItem -Recurse src -Filter *.java)
```
### 6.2 Run
```bash
java -cp "build:lib/*" com.expense.Main    # Linux / macOS
java -cp "build;lib/*" com.expense.Main    # Windows
```

### 6.3 Create Runnable JAR (optional)
```bash
jar --create --file ExpenseTracker.jar -C build .
# or on JDK 8: jar cfe ExpenseTracker.jar com.expense.Main -C build .
```
Run with:
```bash
java -cp "ExpenseTracker.jar:lib/*" com.expense.Main   # adjust path separator on Windows
```

---
## 7. Validation Rules
| Field | Rule |
|-------|------|
| Amount | Positive, max 1 million, ≤2 decimals |
| Description | Mandatory, ≤120 chars |
| Category | Mandatory, preset list |
| Date | Not in future |

Violations throw `ValidationException` and surface as error dialogs.

---
## 8. Exception Handling Strategy
| Exception | Thrown By | Typical Cause |
|-----------|-----------|---------------|
| ValidationException | Service layer | Bad user input |
| DAOException | DAO layer | SQL errors, connection loss |

All exceptions propagate to GUI and are shown via `BaseFrame.showError()`.

---
## 9. Team-of-Four Task Split
| Student | Responsibility |
|---------|----------------|
| 1 | Database schema, `model`, `util`, custom exceptions |
| 2 | `dao` package implementation & unit tests |
| 3 | `service` package, validation logic |
| 4 | `gui` package, event wiring, charts |

---
## 10. Incremental Next Steps (Post-Demo)
1. **Budgets table** ➜ progress bar visualisation.  
2. **Recurring transaction predictor** ➜ pattern-finding query.  
3. **User authentication** ➜ multi-user support.  
4. **Reports export** ➜ CSV/PDF using Apache PDFBox.

---
### You now have a fully working Swing + JDBC CRUD application built entirely with the JDK, MySQL, and a couple of JARs—no Maven required.  Happy coding!
