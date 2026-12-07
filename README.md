# springboot

Учебное CRUD-приложение «Пользователи и роли» на Spring Boot.

## Стек

- Java 8, Spring Boot 2.4.4
- Spring MVC, Thymeleaf
- Spring Data JPA, Hibernate
- Spring Security (форма логина, роли `ADMIN`/`USER`)
- PostgreSQL
- Maven

## Функциональность

- логин/логаут;
- список пользователей, создание, редактирование и удаление (для `ADMIN`);
- управление ролями.

## Настройка

1. Создайте базу данных PostgreSQL.
2. Укажите подключение в `src/main/resources/application.properties`
   (`spring.datasource.url`, `username`, `password`).

## Запуск

```bash
mvnw.cmd spring-boot:run   # Windows
./mvnw spring-boot:run     # Linux/macOS
```

Приложение будет доступно на [http://localhost:8080](http://localhost:8080).
