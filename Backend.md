# Chapter 1: Spring Cloud 
> Set up Spring Boot Services

### Annotations
- @Transactional → Proxy
- @Autowired → DI

### Set up Docker
Database must be through Docker Container or native installation

```bash
docker run --name employeeservice_db -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=employeeservice_db -p 3306:3306 -d mysql:8.0 --default-authentication-plugin=mysql_native_password
```

## Project Objectives
Set up root project for modules (microservice) &rarr; No source folder in root project

# Chapter 2: Unit Testing
> Testing with Testcontainers.org

# Chapter 3: Discovery
> No content yet

# Chapter 4: Open Feign
> No content yet

# Chapter 5: Config Service
> No content yet

# Chapter 6: Gateway Service
> No content yet

# Chapter 7: Logging
> No content yet

# Chapter 8: Messaging AMQP
> No content yet

# Chapter 9: Swagger API
> No content yet



