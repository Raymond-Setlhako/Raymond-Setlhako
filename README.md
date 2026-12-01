# Hi, I'm Thabang Setlhako 👋

### BSc IT (Software Engineering) Student | Aspiring Java Backend Developer

I'm a Software Engineering student at **Eduvos**, based in South Africa. My main interest is **backend development and API engineering** — understanding how applications communicate, how business logic is processed, and how data is managed behind the scenes.

I'm currently developing my skills through practical projects using Java, Spring Boot, REST APIs and PostgreSQL.

- 🔭 **Current focus:** Java, Spring Boot and REST API development
- 🗄️ **Databases:** PostgreSQL and SQL
- 🧪 **API testing:** Postman
- 🛠️ **Tools:** IntelliJ IDEA, NetBeans, Git and GitHub
- 🎯 **Career goal:** Java Backend Developer / Software Engineer

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming | Java |
| Backend | Spring Boot, REST APIs |
| Database | PostgreSQL, SQL |
| API Testing | Postman |
| Development Tools | IntelliJ IDEA, NetBeans, VS Code |
| Version Control | Git, GitHub |

---

## 🚀 Featured Projects

### 1. Java Backend Development — REST API

My main backend development project, focusing on building RESTful services using Java and Spring Boot.

**What I'm working on:**
- REST endpoint development
- HTTP methods and status codes
- Controller, Service and Repository architecture
- PostgreSQL integration
- Request validation
- API testing using Postman

[View Repository →](https://github.com/Raymond-Setlhako/Java-Backend-Development-REST-API-s)

### 2. Java SE Learning

A collection of Java exercises and practical projects documenting my progress with Java programming fundamentals.

**Topics covered:**
- Variables and data types
- Operators and conditional statements
- Loops and methods
- Arrays and strings
- Object-oriented programming

[View Repository →](https://github.com/Raymond-Setlhako/java-se-learning)

---

## ⚙️ Backend Architecture Simulations

These diagrams demonstrate backend concepts and application workflows that I'm learning and implementing.

### 01. API Request & Response Lifecycle

How a client communicates with a Spring Boot API and retrieves information from a database.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Controller
    participant Service
    participant Repository
    participant DB as PostgreSQL

    Client->>Controller: GET /students
    Controller->>Service: getAllStudents()
    Service->>Repository: findAll()
    Repository->>DB: SELECT * FROM students
    DB-->>Repository: Student records
    Repository-->>Service: Return records
    Service-->>Controller: Return result
    Controller-->>Client: 200 OK + JSON
```

### 02. Spring Boot Application Architecture

Understanding how different layers communicate and separate responsibilities.

```mermaid
flowchart TD
    A["Client / Frontend"] --> B["REST Controller"]
    B --> C["Service Layer"]
    C --> D["Repository Layer"]
    D --> E[("PostgreSQL Database")]

    B -.-> F["Request Validation"]
    C -.-> G["Business Logic"]
    D -.-> H["Data Access"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef dark fill:#1E40AF,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px

    class A,B,C,D blue
    class E dark
```

### 03. Database CRUD Operations

The four fundamental operations used to manage application data.

```mermaid
flowchart TD
    A["API Request"] --> B{"HTTP Method"}

    B -->|"POST"| C["CREATE"]
    B -->|"GET"| D["READ"]
    B -->|"PUT / PATCH"| E["UPDATE"]
    B -->|"DELETE"| F["DELETE"]

    C --> G[("PostgreSQL")]
    D --> G
    E --> G
    F --> G

    G --> H["API Response"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef dark fill:#1E40AF,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px

    class A,B,C,D,E,F,H blue
    class G dark
```

| HTTP Method | CRUD Operation | Purpose |
|---|---|---|
| `POST` | Create | Add a new resource |
| `GET` | Read | Retrieve information |
| `PUT / PATCH` | Update | Modify existing information |
| `DELETE` | Delete | Remove a resource |

---

## 📚 Backend Development Roadmap

My current learning direction and areas I'm working towards.

```mermaid
flowchart TD
    A["Java Fundamentals"] --> B["Object-Oriented Programming"]
    B --> C["SQL & PostgreSQL"]
    C --> D["Spring Boot"]
    D --> E["REST API Development"]
    E --> F["Validation & Exception Handling"]
    F --> G["Authentication & Security"]
    G --> H["Testing & Documentation"]
    H --> I["Deployment & Cloud"]
    I --> J["Production-Ready Backend Projects"]

    classDef current fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef future fill:#EFF6FF,stroke:#93C5FD,color:#1E40AF

    class A,B,C,D,E current
    class F,G,H,I,J future
```

---

## 📊 GitHub Activity

Explore my development journey, repositories and contributions:

[![GitHub](https://img.shields.io/badge/GitHub-Raymond--Setlhako-2563EB?style=flat-square&logo=github&logoColor=white)](https://github.com/Raymond-Setlhako)

[View My Repositories](https://github.com/Raymond-Setlhako?tab=repositories)

---

## 🤝 Let's Connect

I'm interested in connecting with developers, sharing knowledge and collaborating on projects that strengthen my software engineering skills.

- **GitHub:** [Raymond-Setlhako](https://github.com/Raymond-Setlhako)

---

<div align="center">

### Learn. Build. Test. Debug. Improve.

*Focused on becoming a better backend engineer, one project at a time.*

</div>
