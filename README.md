# 🚆 Railspot – Backend

[![Java](https://img.shields.io/badge/Java-14-orange?logo=openjdk)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.2-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-Build-blue?logo=apachemaven)](https://maven.apache.org/)
[![Status](https://img.shields.io/badge/Status-Academic-yellow)]()

**Railspot** is a Java and Spring Boot backend developed for the **Datos 1** course at the Costa Rica Institute of Technology (ITCR). It manages users, tickets, railway routes, and graph-based operations for the Railspot rail transportation application.

It communicates with the [Railspot-Datos1-Frontend](https://github.com/Isaacoun100/Railspot-Datos1-Frontend) to provide the application's backend functionality.

---

## ✨ Main Features

- 👤 User registration and management
- 🎫 Ticket creation and management
- 🗺️ Railway route management
- 🌐 Graph representation of stations and connections
- 🔄 REST API communication with the frontend
- 💾 JSON-based user data
- 🧩 Custom implementations of essential data structures
- ⚙️ Automatic initialization of routes and users on startup

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ☕ **Java 14** | Main programming language |
| 🍃 **Spring Boot 2.3.2** | Backend framework |
| 🌐 **Spring Web** | REST API support |
| 📦 **Apache Maven** | Dependency and build management |
| 🔤 **Apache Commons Lang 3** | Utility classes |
| 📄 **JSON Simple** | JSON file handling |
| 🧪 **JUnit 5** | Unit testing |
| 🔧 **Git** | Source control |

---

## 🧠 Implemented Data Structures

The project includes custom data structure implementations rather than relying exclusively on Java collections:

- 🌐 **Graph** — represents stations and connections
- 🔗 **Graph nodes and edges** — define graph relationships
- ⚖️ **AVL Tree** — stores users in a balanced search structure
- ⛓️ **Linked List** — supports linear collection operations
- 🔗 **Singly Linked List** — stores sequential data
- 🧱 **Nodes** — support lists and graph structures
- 📚 **Linear structures** — provide shared collection behavior

---

## 📁 Project Structure

```text
Railspot-Datos1-Backend/
├── .mvn/                         # Maven Wrapper configuration
├── res/
│   └── data/
│       └── Users.json            # Initial user data
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/itcr/datos/railspot/
│   │   │       ├── RailspotApplication.java
│   │   │       ├── dataStructures/
│   │   │       ├── host/
│   │   │       ├── management/
│   │   │       └── objects/
│   │   └── resources/
│   │       └── application.properties
│   └── test/                     # Spring Boot tests
├── pom.xml                       # Maven configuration
├── mvnw                          # Maven Wrapper for Linux/macOS
├── mvnw.cmd                      # Maven Wrapper for Windows
└── .gitignore
```

---

## 📦 Main Packages

### 🌐 `dataStructures`

Contains the custom graph, AVL tree, linked list, node, and linear structure implementations used throughout the application.

### ⚙️ `management`

Contains the application's management components:

- `GraphRoutes` — initializes and manages railway routes
- `TicketManagement` — manages tickets
- `UserTree` — manages users using an AVL tree

### 🎯 `objects`

Contains the application's domain models:

- `User`
- `Ticket`

### 🖥️ `host`

Contains web hosting and HTTP-related functionality.

---

## 🚀 Application Startup

The application initializes the graph and user tree before starting the Spring server:

```java
@SpringBootApplication
public class RailspotApplication {
    public static void main(String[] args) {
        UserTree.initUserTree();
        GraphRoutes.initGraph();
        SpringApplication.run(RailspotApplication.class, args);
    }
}
```

---

## ✅ Requirements

Make sure you have installed:

- ☕ Java 14 or newer
- 📦 Git
- 🌐 Internet access for Maven dependencies

An IDE such as IntelliJ IDEA or Eclipse is optional but recommended.

---

## ⬇️ Installation

Clone the repository:

```bash
git clone https://github.com/Isaacoun100/Railspot-Datos1-Backend.git
cd Railspot-Datos1-Backend
```

---

## ▶️ Running the Project

### 🐧 Linux or macOS

```bash
./mvnw spring-boot:run
```

### 🪟 Windows

```bat
mvnw.cmd spring-boot:run
```

### 📦 Build and run the JAR

```bash
./mvnw clean package
java -jar target/railspot-0.0.1-SNAPSHOT.jar
```

By default, Spring Boot starts the application at:

```text
http://localhost:8080
```

You can change the port in:

```text
src/main/resources/application.properties
```

---

## 🔨 Build and Tests

### Compile the project

```bash
./mvnw clean compile
```

### Create the executable JAR

```bash
./mvnw clean package
```

### Run tests

```bash
./mvnw test
```

---

## 🔗 Frontend Integration

This repository works together with:

[**Railspot-Datos1-Frontend**](https://github.com/Isaacoun100/Railspot-Datos1-Frontend)

### Recommended setup

1. 🚀 Start the backend
2. 🔧 Configure the frontend API URL
3. 💻 Start the frontend
4. 🎫 Create users, purchase tickets, and explore railway routes

---

## 🗺️ How It Works

```text
┌───────────────┐       HTTP/REST       ┌────────────────┐
│   Frontend    │ ───────────────────▶  │  Spring Boot   │
│               │ ◀───────────────────  │    Backend     │
└───────────────┘       JSON Responses  └────────────────┘
                                                │
                                                ▼
                                    ┌───────────────────────┐
                                    │ Custom Data Structures│
                                    ├───────────────────────┤
                                    │ Graph                 │
                                    │ AVL Tree              │
                                    │ Linked Lists          │
                                    │ Tickets and Users     │
                                    └───────────────────────┘
```

---

## 🔮 Future Improvements

- 🗄️ PostgreSQL or MySQL integration
- 🔐 Authentication and authorization
- 📚 Swagger/OpenAPI documentation
- 🧪 Greater unit and integration test coverage
- 🐳 Docker and Docker Compose support
- 🌍 Environment-variable configuration
- ⚠️ Improved validation and error responses
- 📄 Pagination and filtering
- 🗺️ Advanced route algorithms such as Dijkstra or A*
- 📊 Logging and application monitoring
- 🧾 API and project licensing

---

## 📌 Repository Information

- **Repository:** [Isaacoun100/Railspot-Datos1-Backend](https://github.com/Isaacoun100/Railspot-Datos1-Backend)
- **Main language:** Java
- **Default branch:** `master`
- **Framework:** Spring Boot
- **License:** Not specified
- **Project type:** Academic project

---

## 👥 Authors

- [Isaac Herrera Monge](https://github.com/Isaacoun100)
- [NJohnsonCR](https://github.com/NJohnsonCR)
