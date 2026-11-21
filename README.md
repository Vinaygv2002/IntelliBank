# IntelliBank – Banking Portal REST API

A secure Banking Portal REST API developed using **Java, Spring Boot, and Spring Security**. This project provides RESTful services for managing banking operations, user authentication, accounts, fund transfers, and transaction history.

## 🚀 Project Overview

IntelliBank aims to provide secure and efficient banking operations through REST APIs. It uses JWT-based authentication and Spring Security to protect banking resources and manage authorized access.

## ✨ Features

- **User Registration:** Register new users with personal details.
- **User Authentication:** Secure login using JWT authentication.
- **Account Management:** Manage banking account information.
- **PIN Management:** Create and validate account PINs.
- **Cash Deposit:** Deposit money into bank accounts.
- **Cash Withdrawal:** Withdraw money with account validation.
- **Fund Transfer:** Transfer funds between accounts.
- **Transaction History:** Retrieve account transaction details.
- **Security:** Secure API endpoints using Spring Security and JWT.
- **Exception Handling:** Handle application errors using centralized exception handling.
- **API Documentation:** Explore and test REST endpoints using Swagger UI.

## 🛠️ Technologies Used

- **Backend:** Java 17, Spring Boot
- **Frameworks:** Spring MVC, Spring Security
- **ORM:** Spring Data JPA, Hibernate
- **Database:** MySQL
- **Authentication:** JWT
- **Caching:** Redis
- **API Testing:** Postman
- **Documentation:** Swagger / OpenAPI
- **Build Tool:** Maven

## ⚙️ Installation and Setup

### Prerequisites

- Java 17
- MySQL
- Redis
- Maven
- IntelliJ IDEA or Eclipse

### 1. Clone the Repository

```bash
git clone https://github.com/Vinaygv2002/IntelliBank.git
```

### 2. Navigate to the Backend Project

```bash
cd IntelliBank/BankingPortal-API-main/BankingPortal-API-main
```

### 3. Configure the Database

Create a MySQL database and configure your database connection details in `application.properties`.

Configure the required Redis and email settings if those services are enabled.

**Important:** Do not commit database passwords, JWT secrets, or other sensitive configuration values.

### 4. Build the Project

Using Maven Wrapper:

```bash
mvnw clean install
```

On Windows PowerShell:

```powershell
.\mvnw.cmd clean install
```

### 5. Run the Application

```powershell
.\mvnw.cmd spring-boot:run
```

The application will start on:

```text
http://localhost:8080
```

## 📖 API Documentation

Swagger UI can be used to explore and test the available REST API endpoints.

After starting the application, try:

```text
http://localhost:8080/swagger-ui/index.html
```

## 🧪 API Testing

API endpoints can be tested using:

- Postman
- Swagger UI

For protected endpoints, provide the JWT access token in the Authorization header.

## ⚠️ Error Handling

The application uses centralized exception handling to manage common errors, including:

- Invalid login credentials
- Unauthorized access
- Account not found
- Insufficient account balance
- Invalid account PIN
- Invalid fund transfer requests

## 📂 Project Structure

```text
BankingPortal-API
 ├── src
 │   ├── main
 │   │   ├── java
 │   │   │   └── com
 │   │   │       └── webapp
 │   │   │           └── bankingportal
 │   │   └── resources
 │   └── test
 ├── pom.xml
 ├── mvnw
 └── README.md
```

## 👨‍💻 Author

**Vinay GV**

GitHub: [Vinaygv2002](https://github.com/Vinaygv2002)

Repository: [IntelliBank](https://github.com/Vinaygv2002/IntelliBank)

## 🙏 Acknowledgement

This project is based on and customized from the original Banking Portal API repository by [abhi9720](https://github.com/abhi9720/BankingPortal-API). Refer to the original repository for project history and updates.

Original API Documentation: [Banking Portal API Wiki](https://github.com/abhi9720/BankingPortal-API/wiki)

---

⭐ If you find this project useful, consider starring the repository!
