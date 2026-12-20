# 🏋️ Fitness Tracker Application

A backend-focused Fitness Tracker application built using **Java, Spring Boot, Spring Security, JWT, and MySQL**. The application allows users to manage their accounts, track fitness activities, and receive personalized fitness recommendations through RESTful APIs.

---

## 📌 Project Overview

The Fitness Tracker Application is designed to help users maintain and manage their fitness activities through a secure backend system.

It provides user registration and authentication, fitness activity management, and a recommendation module. The application uses JWT-based authentication to secure API endpoints and MySQL to store application data.

The project follows a layered architecture to maintain separation of concerns, improve code organization, and support future enhancements.

## ✨ Key Features

### 1. User Management
- User registration and account management.
- Stores user details, including email, password, first name, and last name.
- Uses UUID for unique user identification.
- Maintains account creation and update timestamps.

### 2. Authentication and Authorization
- Implemented Spring Security for application security.
- JWT-based authentication for user login.
- Secures protected REST API endpoints.
- Uses a JWT authentication filter to validate incoming requests.

### 3. Fitness Activity Tracking
- Allows users to manage fitness activity records.
- Stores activity information associated with individual users.
- Supports additional activity metrics.
- Uses Spring Data JPA and Hibernate for database operations.

### 4. Fitness Recommendations
- Provides a recommendation module for fitness-related suggestions.
- Uses fitness activity information as input for generating recommendations.
- Maintains recommendation records associated with users.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming language |
| Spring Boot | Backend application framework |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| Spring Data JPA | Database access and persistence |
| Hibernate | Object-relational mapping |
| MySQL | Relational database |
| Maven | Dependency management and build automation |
| REST APIs | Communication between clients and backend |

---

## 🏗️ Project Architecture

The application follows a layered architecture.

```text
Fitness Tracker Application
          |
          v
    Controller Layer
          |
          v
      Service Layer
          |
          v
    Repository Layer
          |
          v
      MySQL Database

Security Layer:
Spring Security + JWT
```

### Architecture Components

- **Controller Layer:** Handles HTTP requests and sends appropriate responses.
- **Service Layer:** Contains business logic and application functionality.
- **Repository Layer:** Performs database operations using Spring Data JPA.
- **Model/Entity Layer:** Defines application entities and their database relationships.
- **DTO Layer:** Handles structured request and response data.
- **Security Layer:** Manages authentication, authorization, and JWT validation.

---

## 🗄️ Database Design

The application uses MySQL for persistent data storage.

### 1. User Entity

Represents registered users in the application.

| Property | Description |
|---|---|
| id | Unique UUID of the user |
| email | User's email address |
| password | Encrypted password |
| firstName | User's first name |
| lastName | User's last name |
| createdAt | Account creation timestamp |
| updatedAt | Last account update timestamp |

### 2. Activity Entity

Represents fitness activities performed by users.

Stores activity-related information, associated user details, and additional metrics.

### 3. Recommendation Entity

Stores fitness recommendations associated with users.

Recommendations are generated through the application's recommendation module using fitness activity information.

---

## ⚙️ How to Run the Project

### Prerequisites

Make sure the following software is installed:

- Java JDK
- Maven
- MySQL Server
- IntelliJ IDEA or another Java IDE
- Postman (for API testing)

### Step 1: Clone the Repository

Clone the repository using:

```bash
git clone https://github.com/YOUR_USERNAME/fitness-tracker-application.git
```

Navigate to the project directory:

```bash
cd fitness-tracker-application
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Open the Project

Open IntelliJ IDEA and select:

**File → Open → Select the extracted project folder**

Wait for Maven to download the required dependencies.

### Step 3: Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE fitness_tracker;
```

### Step 4: Configure Application Properties

Open:

```text
src/main/resources/application.properties
```

Configure your database credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/fitness_tracker
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace the username and password with your MySQL credentials.

**Security Note:** Do not commit actual database passwords or JWT secrets to GitHub. Use environment variables or a local configuration file for sensitive values.

### Step 5: Build the Application

Open the terminal in the project directory and execute:

```bash
mvn clean install
```

This command downloads dependencies, compiles the source code, and builds the application.

### Step 6: Run the Application

Execute:

```bash
mvn spring-boot:run
```

Alternatively, run the main Spring Boot application class directly from IntelliJ IDEA.

The application runs on port `8080` by default, unless configured otherwise.

### Step 7: Test the APIs

Open Postman and test the available REST API endpoints.

Test the following functionalities:

- User registration.
- User authentication and JWT generation.
- Access to protected endpoints.
- Fitness activity management.
- Fitness recommendation generation.

Ensure the application starts successfully before sending API requests.

---

## 📂 Project Structure

```text
Fitness-Tracker/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       ├── dto/
│   │   │       └── security/
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── .gitignore
└── README.md
```

*Note: The structure above illustrates the logical organization. Actual package names and folders may differ.*

---

## 🔐 Security Implementation

The application uses Spring Security and JWT to protect its REST APIs.

The authentication process follows these general steps:

1. A user registers an account.
2. The user authenticates using their credentials.
3. The application generates a JWT after successful authentication.
4. The client includes the token in subsequent protected API requests.
5. A JWT authentication filter validates the token.
6. Authorized requests are processed by the application.

---

## 🚀 Future Enhancements

- Integration with external fitness tracking services.
- Advanced fitness analytics and activity statistics.
- Improved personalized recommendation capabilities.
- API documentation using Swagger/OpenAPI.
- Docker-based application deployment.
- Additional automated unit and integration tests.

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

- Java backend development.
- Spring Boot application development.
- RESTful API design and implementation.
- Spring Security and JWT authentication.
- MySQL database integration.
- Hibernate and Spring Data JPA.
- Entity relationships and persistence.
- Layered software architecture.
- Maven project management.

---

## 👨‍💻 Author

**Ashrith Gaddam**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/YOUR_USERNAME

LinkedIn: https://www.linkedin.com/in/ashrith-gaddam-983b9b228/

---

⭐ If you find this project useful, feel free to explore the repository and provide feedback.
