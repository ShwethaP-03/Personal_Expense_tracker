# Personal Expense Tracker

A Java Swing desktop application for managing personal expenses with MySQL database integration.

## Features

- ✅ Add, view, edit, and delete expenses
- ✅ Category-based filtering (Food, Transport, Bills, Entertainment, Others)
- ✅ Real-time expense totals
- ✅ MySQL database integration
- ✅ Data validation and error handling
- ✅ Clean GUI with Swing components

## Technology Stack

- **Language**: Java 8+ (tested on Java 21 LTS)
- **UI Framework**: Java Swing/AWT
- **Database**: MySQL
- **JDBC Driver**: MySQL Connector/J
- **Architecture**: Layered (GUI → Service → DAO → Database)

## Database Configuration

The application is configured to connect to MySQL on:
- **Host**: localhost
- **Port**: 3307
- **Database**: expense_tracker
- **Username**: root
- **Password**: (empty)

## Project Structure

```
├── src/                    # Source code
│   └── com/expense/
│       ├── Main.java      # Application entry point
│       ├── dao/           # Data Access Objects
│       ├── service/       # Business logic layer
│       ├── gui/           # Swing GUI components
│       ├── model/         # Data models
│       ├── util/          # Database utilities
│       └── exception/     # Custom exceptions
├── lib/                   # External JAR files
├── docs/                  # Project documentation
├── sql/                   # Database schema
└── build/                 # Compiled classes
```

## Setup Instructions

1. **Prerequisites**:
   - Install JDK 8 or higher
   - Install MySQL server
   - Download MySQL Connector/J JAR file

2. **Database Setup**:
   - Start MySQL server on port 3307
   - The application will automatically create the database and table

3. **Compilation**:
   ```bash
   # Windows
   compile.bat
   
   # Linux/macOS
   javac -d build -cp "lib/*" src/com/expense/**/*.java
   ```

4. **Run Application**:
   ```bash
   # Windows
   run.bat
   
   # Linux/macOS
   java -cp "build:lib/*" com.expense.Main
   ```

## Database Schema

```sql
CREATE TABLE expenses (
    expense_id INT AUTO_INCREMENT PRIMARY KEY,
    amount DECIMAL(10,2) NOT NULL CHECK (amount>0),
    description VARCHAR(120) NOT NULL,
    category VARCHAR(40) NOT NULL,
    expense_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Usage

1. **Add Expense**: Click "Add Expense" to create a new expense entry
2. **View Expenses**: Click "View Expenses" to see all recorded expenses
3. **Filter by Category**: Use the dropdown filter to view expenses by category
4. **Edit/Delete**: Select an expense and use the toolbar buttons
5. **Test Connection**: Use "Test DB Connection" to verify database connectivity

## Validation Rules

- **Amount**: Must be greater than 0, maximum 1,000,000, up to 2 decimal places
- **Description**: Required, maximum 120 characters
- **Category**: Must be one of: Food, Transport, Bills, Entertainment, Others
- **Date**: Required, cannot be in the future

## Error Handling

- Custom exception handling for database operations
- User-friendly error messages
- Input validation with immediate feedback
- Automatic database connection recovery

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.
