# 🏢 Enterprise Asset Management System

A web-based **Enterprise Asset Management System** developed using Java EE technologies to manage and organize enterprise assets and devices efficiently. The application provides a structured way to handle asset-related information through a centralized system with database integration.

## 🚀 Project Overview

The Enterprise Asset Management System is designed to simplify the management of organizational assets and devices. It uses Java Servlets for server-side processing, JSP for dynamic web pages, JDBC for database connectivity, and MySQL for persistent data storage.

The project follows the **DAO (Data Access Object) design pattern** to separate database operations from business logic, making the application easier to maintain and extend.

## ✨ Key Features

- **Asset Management:** Manage enterprise asset information.
- **Device Management:** Organize and maintain device-related records.
- **Database Integration:** Store and retrieve information using MySQL and JDBC.
- **Dynamic Web Pages:** Generate dynamic content using JSP.
- **Server-Side Processing:** Handle application requests using Java Servlets.
- **DAO Architecture:** Separate database operations from application logic.
- **Responsive UI:** Styled using Tailwind CSS.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java |
| Backend | Java Servlets |
| Frontend | JSP, HTML5, CSS3 |
| Styling | Tailwind CSS |
| Database | MySQL |
| Database Connectivity | JDBC |
| Architecture | DAO Pattern |
| Server | Apache Tomcat |
| IDE | Eclipse IDE |

## 🏗️ Application Architecture

The application follows a layered structure:

1. **Presentation Layer:** JSP pages handle the user interface and display dynamic content.
2. **Controller Layer:** Java Servlets receive HTTP requests and coordinate application operations.
3. **DAO Layer:** Handles database operations using JDBC.
4. **Database Layer:** MySQL stores application data.

## 📂 Project Structure

```text
Enterprise-Asset-Management-System/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── controller/
│   │   │   ├── dao/
│   │   │   ├── model/
│   │   │   └── ...
│   │   │
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       ├── css/
│   │       ├── js/
│   │       └── ...
│   │
├── database/
│
└── README.md
```

*Note: The structure above illustrates the intended architectural organization. Adjust it to match the actual repository.*

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Java JDK
- Apache Tomcat Server
- MySQL Server
- Eclipse IDE (or another Java IDE)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/elitevarun/Enterprise-Asset-Management-System.git
```

### 2. Open the Project

- Open Eclipse IDE.
- Import the project into your workspace.
- Configure the Apache Tomcat server.
- Resolve any required project dependencies.

### 3. Configure MySQL

- Start your MySQL server.
- Create the required database.
- Import the project's SQL script, if provided.
- Update the database connection details in the JDBC configuration.

### 4. Configure Tomcat

- Add Apache Tomcat to Eclipse.
- Configure the project to run on the server.
- Deploy the application.

### 5. Run the Application

Start the Tomcat server and access the application through your browser:

```text
http://localhost:8080/Enterprise-Asset-Management-System/
```

*The context path may vary depending on your deployment configuration.*

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Java EE web application development.
- Java Servlets and JSP.
- JDBC and MySQL database integration.
- DAO design pattern and layered architecture.
- HTTP request and response handling.
- Dynamic web application development.
- Deploying Java web applications using Apache Tomcat.

## 🔮 Future Enhancements

- Implement role-based access control.
- Add advanced asset search and filtering.
- Introduce asset tracking and maintenance history.
- Generate downloadable asset reports.
- Improve application security and validation.

## 👨‍💻 Author

**Varun V**

Java Full Stack Developer

- GitHub: [@elitevarun](https://github.com/elitevarun)

---

⭐ If you find this project useful, consider giving it a star!
