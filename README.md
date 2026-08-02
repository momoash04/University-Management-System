# 🎓 University Management System

A comprehensive and scalable **University Management System** designed to streamline administrative operations, manage academic records, and enhance communication between students, faculty, and administration. This project follows modern software engineering principles and boasts a decoupled architecture utilizing a Spring Boot backend and a React frontend.

---

## 📖 Table of Contents
1. [Project Overview](#project-overview)
2. [Project Management & Methodology](#project-management--methodology)
3. [Architecture & Database Design](#architecture--database-design)
4. [Technology Stack](#technology-stack)
5. [Key Features](#key-features)
6. [Project Structure](#project-structure)
7. [Getting Started](#getting-started)
8. [API Overview](#api-overview)
9. [Future Enhancements](#future-enhancements)
10. [License](#license)

---

## 🌟 Project Overview

The University Management System is a centralized platform tailored to handle the complex and varied data needs of a higher education institution. It manages everything from student enrollments and course catalogs to faculty assignments and departmental organization. 

Our goal was to build a highly adaptable system capable of evolving alongside the university's changing requirements, maintaining robust data integrity and providing a seamless, responsive user experience.

---

## 🎯 Project Management & Methodology

To ensure the successful and timely delivery of this project, our team adhered strictly to the **Agile SCRUM methodology**.

- **SCRUM Framework:** We worked in iterative sprints, conducting daily stand-ups, sprint planning sessions, sprint reviews, and retrospectives. This allowed us to continuously deliver functional increments, adapt to changing requirements, and maintain a high level of team collaboration.
- **Jira for Tracking:** We utilized **Jira** as our primary project management and issue-tracking tool. All user stories, epics, tasks, and bug reports were meticulously logged and tracked on our Jira Scrum board. This provided complete transparency into our development progress and helped us accurately estimate and manage our velocity.

---

## 🏗️ Architecture & Database Design

### The EAV (Entity-Attribute-Value) Model
One of the core architectural decisions in this project was the implementation of the **Entity-Attribute-Value (EAV) model** for specific database components. 

Universities often require highly customizable data structures (e.g., custom attributes for specific courses, diverse student profile fields, unique departmental requirements). Traditional relational schemas can become rigid and bloated when dealing with sparse or frequently changing attributes. 

By incorporating the EAV model, we achieved:
- **Maximum Flexibility:** New attributes can be added dynamically without requiring database schema alterations (no `ALTER TABLE` statements needed).
- **Scalability:** The system easily accommodates new entities and attributes as the university's operational scope expands.
- **Dynamic Forms:** The frontend can render forms dynamically based on the attributes defined in the database, allowing administrators to customize data collection seamlessly.

### Decoupled Client-Server Architecture
The application is split into two distinct applications:
- **RESTful API Backend:** Handles all business logic, data validation, and database interactions.
- **SPA Frontend:** A Single Page Application that consumes the backend APIs, providing a fast, interactive user interface.

---

## 💻 Technology Stack

### Backend
- **Java 22:** Core programming language.
- **Spring Boot 3.5.7:** Framework for rapid application development.
- **Spring Data JPA / Hibernate:** ORM for database interactions.
- **Microsoft SQL Server:** Primary relational database management system.
- **Lombok:** Boilerplate code reduction.
- **Maven:** Dependency management and build tool.

### Frontend
- **React 19:** UI library for building the Single Page Application.
- **React Router DOM:** For client-side routing.
- **Axios:** For making HTTP requests to the backend REST API.
- **Node.js & npm:** Runtime environment and package manager.

---

## ✨ Key Features

- **Dynamic Data Management:** Leveraging the EAV model to allow custom fields for students, faculty, and courses.
- **Student Portal:** Students can view their courses, grades, schedules, and manage their personal profiles.
- **Faculty Dashboard:** Instructors can manage their assigned courses, input grades, and communicate with enrolled students.
- **Administrative Control Panel:** Comprehensive management of users, roles, departments, and dynamic system attributes.
- **Responsive UI:** A modern, mobile-friendly interface built with React.

---

## 📂 Project Structure

```text
University-Management-System/
│
├── backend/                  # Spring Boot Application
│   ├── src/main/java/        # Java source code
│   ├── src/main/resources/   # Application properties & static assets
│   └── pom.xml               # Maven configuration
│
└── frontend/                 # React Application
    ├── public/               # Public assets (index.html, etc.)
    ├── src/                  # React components, pages, and services
    └── package.json          # Node dependencies and scripts
```

---

## 🚀 Getting Started

### Prerequisites
- **Java Development Kit (JDK) 22**
- **Node.js (v18+ recommended)**
- **Microsoft SQL Server**
- **Maven** (optional, wrapper provided)

### 1. Database Setup
1. Ensure your SQL Server instance is running.
2. Create a new database named `university_db` (or as configured in your application properties).
3. Update the `backend/src/main/resources/application.properties` with your SQL Server credentials:
   ```properties
   spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=university_db;encrypt=true;trustServerCertificate=true;
   spring.datasource.username=YOUR_USERNAME
   spring.datasource.password=YOUR_PASSWORD
   ```

### 2. Running the Backend
Navigate to the backend directory and run the Spring Boot application using the Maven wrapper:
```bash
cd backend
./mvnw spring-boot:run
```
The backend API will start on `http://localhost:8080`.

### 3. Running the Frontend
Navigate to the frontend directory, install dependencies, and start the React development server:
```bash
cd frontend
npm install
npm start
```
The frontend application will open in your default browser at `http://localhost:3000`. API requests are automatically proxied to the backend via the proxy configuration in `package.json`.

---

## 📡 API Overview

The backend exposes a comprehensive RESTful API. Below are a few general endpoints:
- `GET /api/students` - Retrieve a list of students.
- `POST /api/students` - Register a new student (supports dynamic EAV attributes).
- `GET /api/courses` - Retrieve the course catalog.
- `GET /api/attributes` - Fetch dynamically defined attributes for form rendering.

*(Note: Detailed API documentation can be accessed via Swagger/OpenAPI once the backend is running, if configured).*

---

## 🔮 Future Enhancements

- **Authentication & Authorization:** Implementation of Spring Security and JWT for robust role-based access control (Admin, Faculty, Student).
- **Payment Gateway Integration:** For handling tuition fee payments securely.
- **Real-time Notifications:** WebSockets integration for instant updates regarding schedules and grades.
- **Dockerization:** Containerizing both the frontend and backend for seamless deployment.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
