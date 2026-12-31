# Spring MVC + Hibernate CRUD

Веб-приложение для управления пользователями: просмотр списка, добавление, редактирование и удаление. Данные из форм проверяются, ошибки показываются рядом с полями.

## Технологии
- Java 21, Maven
- Spring MVC и Spring ORM (настройка через JavaConfig, без Spring Boot)
- Hibernate (JPA, EntityManager)
- Bean Validation (Hibernate Validator)
- MySQL
- Thymeleaf
- Apache Tomcat 11

## Запуск
1. Установить и запустить MySQL 8 (порт 3306). База `spring_crud` создаётся автоматически, пользователю нужны права на её создание.
2. Задать переменные окружения (PowerShell):
   - `$env:DB_USER='root'`
   - `$env:DB_PASSWORD='ваш_пароль'` (обязательно, без неё приложение не запустится)
3. Собрать проект: `.\mvnw.cmd clean package`
4. Скопировать `target\spring-crud.war` в папку `webapps` Tomcat 11.
5. В той же консоли запустить Tomcat: `bin\catalina.bat run` из папки Tomcat.
6. Открыть http://localhost:8080/spring-crud/users