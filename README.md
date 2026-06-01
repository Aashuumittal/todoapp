# Todo Management Application

A web-based Todo Management Application built using Spring Boot, Spring MVC, Thymeleaf, and Spring Data JPA. The application allows users to create, update, delete, and manage tasks through a simple and intuitive interface.

## Features

- Create new tasks
- View all tasks
- Update existing tasks
- Delete tasks
- Mark tasks as completed
- Server-side validation
- Responsive and user-friendly UI
- MVC architecture implementation

## Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring MVC
- Spring Data JPA

### Frontend
- Thymeleaf
- HTML5
- CSS3
- Bootstrap

### Database
- H2 Database

### Build Tool
- Maven

## Project Structure

```
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── service
│   │   ├── repository
│   │   ├── model
│   │   └── TodoApplication.java
│   └── resources
│       ├── templates
│       ├── static
│       └── application.properties
└── test
```

## Application Workflow

1. User opens the application.
2. User can add a new task.
3. Tasks are stored in the database.
4. Users can view all existing tasks.
5. Users can edit task details.
6. Users can mark tasks as completed.
7. Users can delete tasks when no longer needed.

## Screenshots

### Home Page
_Add project screenshots here_

### Add Task
_Add project screenshots here_

### Task List
_Add project screenshots here_

## Installation & Setup

### Clone Repository

```bash
git clone https://github.com/your-username/todo-management-app.git
cd todo-management-app
```

### Build Project

```bash
mvn clean install
```

### Run Application

```bash
mvn spring-boot:run
```

### Access Application

Open your browser and visit:

```text
http://localhost:8080
```

## Configuration

### Change Server Port

```properties
server.port=8081
```

### H2 Database Console

```properties
spring.h2.console.enabled=true
```

Access:

```text
http://localhost:8080/h2-console
```

## Learning Outcomes

This project demonstrates:

- Spring Boot fundamentals
- MVC architecture
- CRUD operations
- Dependency Injection
- Spring Data JPA
- Database integration
- Form handling and validation
- Thymeleaf template engine
- Maven project management

## Future Enhancements

- User Authentication & Authorization
- JWT Security
- PostgreSQL Integration
- REST API Support
- Task Categories
- Due Dates and Reminders
- Docker Deployment
- React Frontend Integration

## Author

Ashu Mittal

