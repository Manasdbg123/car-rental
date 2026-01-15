# Car Rental Project

A web application simulating a car rental service where users can browse available cars, purchase rental packages, and pick up their selected vehicles. The project was primarily created to practice JUnit and Mockito testing in a real-world Spring Boot application.

## Technologies Used

Backend: Java 17, Spring Boot v2.5.5, Spring Web MVC, Spring Data JPA, Spring Security with JWT

Database: MySQL Community Server v8.0.27

Build & Tools: Maven v3.8.2, Lombok

Testing: JUnit 5, Mockito

## How To Run

1. Install [MySQL](https://dev.mysql.com/downloads/installer/)
2. Execute command `git clone https://github.com/Tomasz3976/car-rental-project.git`
3. Execute command `cd car-rental-project`
4. Configure datasource in _main/resources/application.yml_

```
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/carrentaldb
    username: username
    password: password
```

5. Configure datasource in _test/resources/application.yml_

```
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/carrentaltestdb
    username: username
    password: password
```

6. Execute command `mvn clean install`
7. Execute command `mvn spring-boot:run`
8. The server is running on **localhost:8080**

#### In order to login, enter the username and password for the account with selected role:

|  Role   | Username | Password |
| :-----: | :------: | :------: |
|  User   |   user   |   user   |
| Manager | manager  | manager  |
|  Admin  |  admin   |  admin   |
