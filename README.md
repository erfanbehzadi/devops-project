# Jenkins / Maven CI project

![GitHub Actions](https://github.com/erfanbehzadi/devops-project/actions/workflows/ci.yml/badge.svg?branch=main)

## Automated validation

GitHub Actions runs `mvn clean verify` on Java 11 and confirms that the WAR artifact is produced. The Jenkinsfile contains the environment-specific SonarQube and Nexus stages; those require a configured Jenkins controller, plugins, tools, and credentials and are not simulated by this GitHub workflow.

## Prerequisites
- JDK 11 
- Maven 3 
- MySQL 8

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql


