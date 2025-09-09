# ATM Simulator System

A Java-based ATM (Automated Teller Machine) simulator application built with Swing GUI and MySQL database integration. This project provides a complete ATM experience with features like login, transactions, balance inquiry, withdrawals, deposits, and more.

## Features

- **User Authentication**: Secure login with card number and PIN
- **Account Management**: Sign up for new accounts
- **Transaction History**: View mini statements and transaction records
- **Financial Operations**:
  - Balance Inquiry
  - Cash Withdrawal
  - Fast Cash options
  - Deposit functionality
- **Modern GUI**: Clean and intuitive Swing-based interface
- **Database Integration**: MySQL backend for data persistence

## Screenshots

The application includes a modern login interface with:
- ATM logo and branding
- Card number input field
- PIN entry (password field)
- Sign In, Clear, and Sign Up buttons

## Prerequisites

Before running this project, ensure you have the following installed:

### Required Software
- **Java Development Kit (JDK) 8 or higher**
  - Download from: [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) or [OpenJDK](https://openjdk.org/)
  - Verify installation: `java -version`

- **MySQL Server 8.0 or higher**
  - Download from: [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
  - Or use XAMPP/WAMP for easier setup

### Optional
- **Apache Ant** (for building from source)
  - Download from: [Apache Ant](https://ant.apache.org/bindownload.cgi)

## Installation & Setup

### 1. Clone or Download the Project
```bash
# If using git
git clone <repository-url>
cd ATM-Simulator-System-master

# Or download and extract the ZIP file
```

### 2. Database Setup

#### Option A: Using MySQL Command Line
1. **Start MySQL Service** (as Administrator):
   ```cmd
   net start MySQL83
   # or for different versions:
   net start MySQL80
   ```

2. **Connect to MySQL**:
   ```cmd
   "C:\Program Files\MySQL\MySQL Server 8.3\bin\mysql.exe" -u root -p
   ```

3. **Create Database and Tables**:
   ```sql
   CREATE DATABASE IF NOT EXISTS bankmanagementsystem;
   USE bankmanagementsystem;
   
   CREATE TABLE IF NOT EXISTS login (
     cardno VARCHAR(50) PRIMARY KEY,
     pin VARCHAR(10) NOT NULL
   );
   
   -- Insert test data
   INSERT INTO login (cardno, pin) VALUES ('12345678', '1234');
   INSERT INTO login (cardno, pin) VALUES ('87654321', '5678');
   ```

#### Option B: Using MySQL Workbench
1. Open MySQL Workbench
2. Connect to your local MySQL server
3. Run the SQL commands from Option A

### 3. Configure Database Connection (if needed)

The application is configured to connect to:
- **Host**: localhost
- **Port**: 3306 (default)
- **Database**: bankmanagementsystem
- **Username**: root
- **Password**: root

If your MySQL setup is different, edit `src/ASimulatorSystem/Conn.java`:
```java
c = DriverManager.getConnection("jdbc:mysql://localhost:3306/bankmanagementsystem", "your_username", "your_password");
```

## Running the Application

### Method 1: Using Pre-compiled Classes (Recommended)

1. **Navigate to the project directory**:
   ```cmd
   cd C:\Users\tulen\Downloads\ATM-Simulator-System-master
   ```

2. **Run the application**:
   ```cmd
   java -cp ATM-Simulator-System\build\classes;lib\jcalendar-1.4.jar ASimulatorSystem.Login
   ```

### Method 2: Building with Ant

1. **Install Apache Ant** (if not already installed)
2. **Navigate to the project directory**:
   ```cmd
   cd ATM-Simulator-System-master\ATM-Simulator-System
   ```

3. **Build the project**:
   ```cmd
   ant clean jar
   ```

4. **Run the JAR file**:
   ```cmd
   java -jar dist\ASimulator.jar
   ```

### Method 3: Using an IDE

1. **Import the project** into your preferred IDE (Eclipse, IntelliJ IDEA, NetBeans)
2. **Add MySQL Connector/J** to the project classpath
3. **Run the `Login.java`** file as the main class

## Usage

### Login
1. Launch the application
2. Enter a valid card number (e.g., `12345678`)
3. Enter the corresponding PIN (e.g., `1234`)
4. Click **SIGN IN**

### Sign Up
1. Click **SIGN UP** on the login screen
2. Follow the registration process
3. Create your card number and PIN

### Available Operations
- **Balance Inquiry**: Check account balance
- **Withdraw Cash**: Withdraw money from account
- **Fast Cash**: Quick withdrawal options
- **Deposit**: Add money to account
- **Mini Statement**: View recent transactions
- **Change PIN**: Update your PIN

## Project Structure

```
ATM-Simulator-System-master/
├── ATM-Simulator-System/
│   ├── src/
│   │   └── ASimulatorSystem/
│   │       ├── Login.java              # Main login interface
│   │       ├── Conn.java               # Database connection
│   │       ├── Transactions.java       # Main transaction menu
│   │       ├── BalanceEnquiry.java     # Balance checking
│   │       ├── Withdrawl.java          # Cash withdrawal
│   │       ├── Deposit.java            # Money deposit
│   │       ├── FastCash.java           # Quick cash options
│   │       ├── MiniStatement.java      # Transaction history
│   │       ├── Pin.java                # PIN change functionality
│   │       ├── Signup.java             # User registration
│   │       ├── Signup2.java            # Registration step 2
│   │       ├── Signup3.java            # Registration step 3
│   │       └── icons/                  # Application icons
│   ├── build/
│   │   └── classes/                    # Compiled Java classes
│   ├── dist/                           # JAR distribution files
│   ├── lib/                            # External libraries
│   ├── nbproject/                      # NetBeans project files
│   ├── build.xml                       # Ant build script
│   └── manifest.mf                     # JAR manifest
├── lib/
│   └── jcalendar-1.4.jar              # Calendar library
└── README.md
```

## Troubleshooting

### Common Issues

#### 1. "Access denied" when starting MySQL
**Solution**: Run Command Prompt as Administrator
```cmd
# Right-click Command Prompt → Run as administrator
net start MySQL83
```

#### 2. "ClassNotFoundException" when running the app
**Solution**: Ensure you're in the correct directory and using the right classpath
```cmd
cd C:\Users\tulen\Downloads\ATM-Simulator-System-master
java -cp ATM-Simulator-System\build\classes;lib\jcalendar-1.4.jar ASimulatorSystem.Login
```

#### 3. Database connection errors
**Solutions**:
- Verify MySQL service is running: `sc query MySQL83`
- Check database exists: `SHOW DATABASES;`
- Verify credentials in `Conn.java`
- Ensure MySQL Connector/J is in classpath

#### 4. Login window not appearing
**Solutions**:
- Check if window opened behind other applications
- Try Alt+Tab to cycle through windows
- Check other monitors if you have multiple displays
- Verify Java is properly installed: `java -version`

#### 5. "Access denied for user 'root'@'localhost'"
**Solution**: Reset MySQL root password
```cmd
# Stop MySQL service
net stop MySQL83

# Start without authentication (keep window open)
"C:\Program Files\MySQL\MySQL Server 8.3\bin\mysqld.exe" --console --skip-grant-tables

# In new admin command prompt, connect and reset password
"C:\Program Files\MySQL\MySQL Server 8.3\bin\mysql.exe" -u root
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
EXIT;

# Stop temporary server (Ctrl+C) and restart service
net start MySQL83
```

## Technical Details

- **Language**: Java
- **GUI Framework**: Java Swing
- **Database**: MySQL
- **JDBC Driver**: MySQL Connector/J
- **Build Tool**: Apache Ant
- **IDE**: NetBeans (project files included)

## Dependencies

- **MySQL Connector/J**: For database connectivity
- **JCalendar**: For date/time functionality (included in lib folder)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you encounter any issues or have questions:
1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Ensure MySQL service is running
4. Check database connection settings

## Future Enhancements

- [ ] Enhanced security features
- [ ] Mobile app version
- [ ] Web-based interface
- [ ] Advanced reporting
- [ ] Multi-language support
- [ ] Cardless transactions

---

**Note**: This is a simulation project for educational purposes. It should not be used for real financial transactions.
"# ATM-Simulator-System-master" 
