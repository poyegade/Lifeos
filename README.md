# LifeOS

**Organize your time. Build better habits. Stay ahead.**

LifeOS is a full-stack scheduling and productivity platform designed to help individuals manage their daily responsibilities, assignments, appointments, habits, and personal goals in one centralized application.

## Project Status

Currently in active development.

## Planned Features

- Personal scheduling and interactive calendars
- Assignment and deadline tracking
- Automated push and email notifications
- Customizable and recurring reminders
- Water and daily habit tracking
- Task management and priority levels
- Secure user registration and authentication
- Public appointment booking
- Productivity analytics
- Responsive mobile and desktop interface
- Dark and light mode

## Technology Stack

### Backend
- Java 25
- Spring Boot
- Spring Security
- Spring Data JPA
- Quartz Scheduler
- Maven

### Frontend
- React
- JavaScript
- HTML
- CSS

### Database
- H2 — Local development
- PostgreSQL — Production

### Development and Deployment
- IntelliJ IDEA
- Git and GitHub
- Docker (planned)
- GitHub Actions (planned)
- JUnit

## Project Structure

```
lifeos/
├── backend/
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Java JDK 25
- Git

### Clone the Repository

```
git clone https://github.com/poyegade/lifeos.git
cd lifeos
```

### Run the Backend

```
cd backend
./mvnw spring-boot:run
```

The backend is configured to run at `http://localhost:8080`.

## Development Goals

LifeOS aims to provide an accessible productivity platform while demonstrating practical software engineering principles, including:

- Object-oriented programming
- REST API development
- Database management
- Secure authentication
- Automated scheduling
- Responsive web development
- Automated testing and CI/CD

## Security and Privacy

LifeOS is being designed to protect personal user information through secure authentication, authorization, and database access controls.

## Author

**Patric Oyegade**

Computer Science Student | Software Developer

GitHub: https://github.com/poyegade