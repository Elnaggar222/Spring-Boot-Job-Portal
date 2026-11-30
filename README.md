# Elnaggar Job Portal

A simple job portal web application built with **Java 17, Spring Boot, Spring MVC, and JSP**.

Users can view available job posts and submit new job opportunities through a web form.

## Features

- View all available job posts.
- Add a new job post.
- Display job details, required experience, and technology stack.
- Select multiple technologies for a job.
- Responsive pages styled with Bootstrap 5.

## Technologies

- Java 17
- Spring Boot 4.2.0
- Spring Web MVC
- JSP and JSTL
- Apache Tomcat Jasper
- Lombok
- Bootstrap 5
- Maven

## Project Structure

```text
JopApp/
├── src/main/java/com/elnaggar/JopApp/
│   ├── JobController.java
│   ├── model/
│   │   └── JobPost.java
│   ├── repo/
│   │   └── JobRepo.java
│   └── service/
│       └── JobService.java
├── src/main/webapp/
│   ├── views/
│   │   ├── home.jsp
│   │   ├── addJob.jsp
│   │   ├── success.jsp
│   │   └── viewAllJobs.jsp
│   ├── style.css
│   └── style1.css
├── src/main/resources/
│   └── application.properties
├── pom.xml
└── README.md
```

## Application Architecture

The application uses a simple layered structure:

- **Model:** `JobPost` represents a job posting.
- **Repository:** `JobRepo` stores and retrieves job posts.
- **Service:** `JobService` handles the job-post operations.
- **Controller:** `JobController` handles HTTP requests and selects JSP views.

## Endpoints

| Method | URL | Description |
|---|---|---|
| GET | `/` or `/home` | Home page |
| GET | `/addjob` | Add-job form |
| POST | `/handleForm` | Submit a job post |
| GET | `/viewalljobs` | Display all job posts |

## Getting Started

### Prerequisites

- JDK 17
- IntelliJ IDEA (or another Java IDE)
- Maven

### Run the application

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/Spring-Boot-Job-Portal.git
   ```

2. Open the project in IntelliJ IDEA.
3. Allow Maven to download the dependencies.
4. Run the Spring Boot main application class, or use:

   ```bash
   mvn spring-boot:run
   ```

5. Open the application:

   ```text
   http://localhost:8080/
   ```

## Configuration

The application uses the following JSP view configuration in `application.properties`:

```properties
spring.application.name=JopApp
spring.mvc.view.prefix=/views/
spring.mvc.view.suffix=.jsp
```

## Data Storage

Job posts are currently stored in an in-memory `ArrayList`. No database is configured.

**Note:** Changes are lost when the application stops or restarts.

## Author

**Mohamed Elnaggar**

- [LinkedIn](https://www.linkedin.com/in/eng-elnaggar/)
- [GitHub](https://github.com/YOUR_USERNAME)
