# 2. Backend

> 📅 **Timeline:** March to April 2027 · 🔜 **Status:** up next

REST API development with Spring Boot, persistence with Spring Data JPA and layered architecture best practices.

## ✅ Checklist

### Web and HTTP
- [ ] HTTP protocol: methods, status codes, headers and request body
- [ ] REST principles and endpoint naming best practices
- [ ] JSON and request testing with Postman or Insomnia

### Spring Boot
- [ ] Creating projects with Spring Initializr
- [ ] Dependency injection and inversion of control
- [ ] `@RestController`, `@Service` and `@Repository`
- [ ] Layered architecture: controller, service and repository
- [ ] DTOs and mapping between entities and responses
- [ ] Bean Validation (`@Valid`, `@NotBlank`, `@Email`)
- [ ] Global error handling with `@RestControllerAdvice`
- [ ] Configuration with `application.properties` and profiles

### Persistence
- [ ] JPA and Hibernate: entities and object-relational mapping
- [ ] Relationships: `@OneToMany`, `@ManyToOne` and `@ManyToMany`
- [ ] Spring Data JPA: repositories and derived queries
- [ ] Pagination and sorting
- [ ] Database migrations with Flyway
- [ ] PostgreSQL integration

### Security and documentation
- [ ] Spring Security: authentication and authorization
- [ ] Stateless authentication with JWT
- [ ] API documentation with Swagger (springdoc-openapi)

## 📂 Structure

```text
02-backend/
├── README.md        # This checklist
├── notes/           # Summaries of each topic
└── exercises/       # Small APIs to practice each concept
```

## 🧪 Stage project

**Hotel management REST API:** bookings, guests and rooms, building on the database model created in college, with Spring Boot, Spring Data JPA, PostgreSQL, validation and JWT authentication.

## 📚 References

- [Spring Boot documentation](https://docs.spring.io/spring-boot/)
- [Official Spring guides](https://spring.io/guides)
- [Spring Data JPA documentation](https://docs.spring.io/spring-data/jpa/reference/)
- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

---

⬅️ [Stage 1: Fundamentals](../01-fundamentals) · ➡️ [Stage 3: Quality and delivery](../03-quality-and-delivery)
