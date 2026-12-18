# Cleat-Tech ⚽

**Cleat-Tech** is a C# Windows Forms desktop application developed as a sports management project. It provides a graphical interface for sports-related information and user registration, with MySQL database connectivity.

## Overview

Cleat-Tech is built using the .NET Framework and Windows Forms. The application uses multiple forms to organize its user interface and connects to a MySQL database for data-related operations.

## Features

- **Windows Forms Interface:** Desktop-based graphical user interface.
- **User Registration:** Registration form with fields for user and academic details.
- **Login Interface:** Email and password-based login screen.
- **Input Validation:** Required-field checks and email format validation.
- **MySQL Connectivity:** Database connection and management using MySQL Connector for .NET.
- **Multi-Form Navigation:** Separate forms for different application screens.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | C# |
| Framework | .NET Framework 4.7.2 |
| UI Technology | Windows Forms |
| Database | MySQL |
| Database Connector | MySql.Data |
| IDE | Visual Studio |
| Version Control | Git & GitHub |

## Project Structure

```text
Cleat-Tech/
│
├── App.config
├── Database.cs
├── Program.cs
│
├── Form1.cs
├── Form1.Designer.cs
├── Form1.resx
│
├── Form2.cs
├── Form2.Designer.cs
├── Form2.resx
│
├── Form3.cs
├── Form3.Designer.cs
│
├── Form4.cs
├── Form4.Designer.cs
│
├── Form5.cs
├── Form5.Designer.cs
│
├── Form6.cs
├── Form6.Designer.cs
│
├── Form7.cs
├── Form7.Designer.cs
│
├── Form8.cs
├── Form8.Designer.cs
│
├── Form9.cs
├── Form9.Designer.cs
│
├── Form10.cs
├── Form10.Designer.cs
│
├── Form11.cs
├── Form11.Designer.cs
│
├── Sports Information.csproj
├── Sports Information.sln
└── packages.config
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Windows OS
- Visual Studio with .NET desktop development workload
- .NET Framework 4.7.2 Developer Pack
- MySQL Server
- MySQL Workbench (optional)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Niranjan-KS/Cleat-Tech.git
   ```

2. Open the project solution:

   ```text
   Sports Information.sln
   ```

   Open it using Visual Studio.

3. Restore the NuGet packages if Visual Studio does not restore them automatically.

4. Configure your MySQL database connection in `Database.cs`.

   The existing code uses a local MySQL database named `book_turf`. Make sure your MySQL server and database configuration match the connection settings.

5. Build and run the project using Visual Studio.

## Screenshots

Screenshots of the running application will be added here.

| Application Screen | Preview |
|---|---|
| Main Screen | `screenshots/main-screen.png` |
| Registration Screen | `screenshots/registration.png` |
| Login Screen | `screenshots/login.png` |
| Other Application Screens | `screenshots/application-screens.png` |

## Learning Outcomes

Through this project, I explored:

- Desktop application development using C# and Windows Forms.
- Event-driven programming and form navigation.
- User input handling and validation.
- Connecting a .NET application to a MySQL database.
- Organizing a multi-form desktop application.

## Author

**Niranjan K**

- GitHub: [Niranjan-KS](https://github.com/Niranjan-KS)

---

*Developed as a sports management application using C#, Windows Forms, .NET Framework, and MySQL.*
