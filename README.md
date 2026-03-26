# Grails REST API Explorer

A learning project exploring Grails 7.x framework conventions, GORM, and REST API development patterns.

## Overview

This repository demonstrates my exploration of Grails framework through building a REST API application. The project focuses on understanding Grails conventions, database operations with GORM, and REST controller implementation.

## Tech Stack

- **Framework:** Grails 7.x
- **Language:** Groovy
- **Build:** Gradle
- **Database:** H2 (dev), PostgreSQL (prod)
- **Testing:** Spock Framework

## Current Implementation

### Completed
- Project initialization with Grails 7.x
- Basic domain models with GORM constraints
- REST controller with CRUD endpoints
- JSON serialization/deserialization

### In Progress
- Advanced GORM relationships
- RESTful URL mappings
- Validation and error handling
- Integration testing

## Running the Application

```bash
./grailsw run-app
```

Access API at: `http://localhost:8080`

## API Endpoints

```
GET    /api/books          # List all books
GET    /api/books/{id}     # Get specific book
POST   /api/books          # Create new book
PUT    /api/books/{id}     # Update book
DELETE /api/books/{id}     # Delete book
```

## Resources

- [Grails Documentation](https://grails.apache.org/docs/latest/)
- [GORM Documentation](https://gorm.grails.org/latest/)
- [Grails Guides](https://guides.grails.org/)

## License

Apache License 2.0
