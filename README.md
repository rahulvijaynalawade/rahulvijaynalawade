from pathlib import Path
import pypandoc

markdown = r"""<h1 align="center">Hi, I'm Rahul Nalawade 👋</h1>

<h3 align="center">Java Full Stack Developer | Java | Spring Boot | Microservices | React.js</h3>

<p align="center">
  Pune, Maharashtra, India · Immediate Joiner
</p>

<p align="center">
  <a href="https://rahulvijaynalawade.github.io/Rahul-Nalawade-Portfolio/">Portfolio</a> ·
  <a href="https://linkedin.com/in/rahulnalawadea">LinkedIn</a> ·
  <a href="https://github.com/rahulvijaynalawade">GitHub</a> ·
  <a href="mailto:rvnalawade8@gmail.com">Email</a>
</p>

---

## About Me

I'm a Java Full Stack Developer with **1.3+ years of experience** developing, enhancing, debugging, and supporting enterprise applications. My primary focus is backend development with **Java, Spring Boot, REST APIs, Microservices, Spring Security, Hibernate, and MySQL**, along with frontend integration using React.js.

My experience includes implementing business logic, developing RESTful services, integrating databases, handling authentication and authorization, troubleshooting defects, and supporting application enhancements.

- 💻 Backend-focused Java Full Stack Developer
- 🔧 Interested in scalable backend systems and microservices architecture
- 🧪 Experience with JUnit, Mockito, and Postman
- 🧠 Solved 300+ Data Structures and Algorithms problems
- 🤝 Familiar with Agile/Scrum, code reviews, debugging, and team collaboration

## Technical Skills

| Category | Technologies |
|---|---|
| Programming Languages | Java, Java 8, JavaScript, SQL |
| Backend | Spring Boot, Spring Framework, Spring MVC, REST APIs, Microservices |
| Security | Spring Security, JWT, Authentication, Authorization, BCrypt |
| ORM & Persistence | Hibernate, JPA, Spring Data JPA |
| Databases | MySQL, SQL Server, Oracle SQL |
| Frontend | React.js, JavaScript, HTML5, CSS3, Bootstrap |
| Microservices & Messaging | Kafka, Eureka, API Gateway, OpenFeign, Resilience4j |
| Testing | JUnit, Mockito, Postman |
| DevOps & Build Tools | Docker, Git, GitHub, Jenkins, Maven, Gradle, CI/CD |
| Development Tools | IntelliJ IDEA, Eclipse, SQL Developer |
| Practices | Agile, Scrum, SDLC, Code Review, Debugging, Troubleshooting |

## Professional Experience

### Java Backend Developer — SmartMatrix Digital Services Pvt. Ltd.
**August 2025 – Present**

Working on enterprise telecom applications involving backend development, business logic, REST API integration, database operations, and microservices communication.

**Key contributions and responsibilities:**
- Developed RESTful APIs and backend services using Java and Spring Boot.
- Implemented business logic using Controller–Service–Repository architecture.
- Worked with Spring Data JPA, Hibernate, MySQL, SQL queries, and database transactions.
- Implemented authentication and authorization using Spring Security, JWT, and BCrypt.
- Added request validation, centralized exception handling, and structured API error responses.
- Worked with microservices and inter-service communication using REST APIs.
- Used Eureka, API Gateway, OpenFeign, and Resilience4j in a microservices-based application.
- Used Docker, Maven, Git, JUnit, Mockito, and Postman during development and testing.
- Collaborated with frontend and QA teams to resolve defects and deliver enhancements.

## Project Experience

### 1. Telecom Activation Business Workflows
**Domain:** Telecommunications

**Technologies:** Java, Java 8, Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, REST APIs, Microservices, React.js, JavaScript, MySQL, Kafka, Eureka, API Gateway, OpenFeign, Resilience4j, AWS, Docker, Maven, Git, JUnit, Mockito, Postman.

Worked on telecom activation workflows involving backend REST API development, business logic implementation, frontend-backend integration, and microservices communication.

**Work highlights:**
- Developed backend APIs and services for telecom activation workflows.
- Implemented business logic with a layered Controller–Service–Repository structure.
- Integrated backend services with React.js components and MySQL persistence.
- Implemented JWT-based authentication and role-based authorization using Spring Security.
- Worked with service discovery, API gateway, inter-service communication, and resilience components.

### 2. cPOS — Central Point of Sales
**Client:** Vodafone Idea Limited  
**Domain:** Telecommunications

**Technologies:** Java, Java 8, Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, REST APIs, Microservices, React.js, MySQL, JWT, BCrypt, AWS, Maven, Git.

cPOS is a telecom activation platform supporting subscriber onboarding and activation processes, including prepaid, postpaid, MNP, and eKYC/sKYC workflows.

**Work highlights:**
- Developed and maintained backend applications using Core Java and Spring Boot.
- Designed and developed RESTful APIs and integrated backend services with React.js.
- Implemented business logic using Controller–Service–Repository architecture.
- Developed database operations using Spring Data JPA, Hibernate, and MySQL.
- Worked on SQL queries and database indexing.
- Implemented request validation, centralized exception handling, and structured API error responses.
- Implemented authentication and authorization using Spring Security, JWT, and BCrypt.
- Supported microservices components and REST-based inter-service communication.

> These are summaries of my professional project experience. Detailed implementation and client-specific source code are not published here.


🚀 Projects
3. Talent Acquisition Portal
Technologies: React.js, Java, Spring Boot, REST APIs, database
technologies.
- Built a full-stack job portal connecting recruiters and job seekers.
- Implemented role-based authentication for Admin, Recruiter, and Job
  Seeker roles.
- Developed REST APIs for job-related operations.
- Supported candidate applications and recruitment workflows.

4. Journal Web Application
Technologies: Spring Boot, Spring Security, MongoDB.
- Developed a backend application using Spring Boot.
- Implemented secure authentication using Spring Security.
- Used MongoDB for data storage.

5. Hangman Game App
Technologies: HTML, CSS, JavaScript, React.js, Bootstrap.
- Created an interactive Hangman game with engaging gameplay.
- Designed a smooth and responsive user experience.
- Implemented game logic for real-time word guessing and feedback.


6. Library Management System
Technologies: Java, Spring Boot, database technologies.
- Developed a full-stack application to manage library operations such
  as book issuance, returns, and user records.
- Built backend support for data storage and transaction processing.
- Designed the application to reduce manual work and improve access to
  library information.

## Education

**Bachelor of Computer Science**  
KCE’s College of Engineering and Management, Jalgaon  
2022 – 2026

## Certification

- Java Spring Boot — Infosys Springboard (August 2026)

## Problem Solving

- Solved **300+ Data Structures and Algorithms problems**.
- Strong understanding of Java OOP, Collections, Exception Handling, Streams, Lambda Expressions, and Multithreading.

## Connect With Me

I'm interested in Java Backend Developer and Java Full Stack Developer opportunities.

- **Email:** [rvnalawade8@gmail.com](mailto:rvnalawade8@gmail.com)
- **LinkedIn:** [linkedin.com/in/rahulnalawadea](https://linkedin.com/in/rahulnalawadea)
- **Portfolio:** [rahulvijaynalawade.github.io/Rahul-Nalawade-Portfolio](https://rahulvijaynalawade.github.io/Rahul-Nalawade-Portfolio/)
- **GitHub:** [github.com/rahulvijaynalawade](https://github.com/rahulvijaynalawade)

---

<p align="center">
  <i>Building reliable backend services, learning continuously, and solving real-world problems with Java.</i>
</p>
"""

out = "/mnt/data/README.md"
pypandoc.convert_text(markdown, "md", format="md", outputfile=out, extra_args=["--standalone"])
print(f"Created: {out}")
  
