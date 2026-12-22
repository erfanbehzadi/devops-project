# VProfile Application — Jenkins CI/CD Pipeline

![GitHub Actions](https://github.com/erfanbehzadi/devops-project/actions/workflows/ci.yml/badge.svg?branch=main)

A Java web application packaged as a WAR file, with a Jenkins pipeline demonstrating build automation, automated tests, code-quality analysis, and artifact publishing.

## Application overview

The application is based on Spring MVC and includes Spring Security, Spring Data JPA, JSP views, and integrations with supporting services.

| Component | Purpose |
|:---|:---|
| Spring MVC / JSP | Web application and user interface |
| Spring Security | Authentication and application security |
| Spring Data JPA / Hibernate | Persistence layer |
| MySQL | Relational database |
| RabbitMQ | Messaging integration |
| Memcached | Caching integration |
| Elasticsearch | Search integration |
| Maven | Build and dependency management |
| Tomcat | Application runtime |

The Maven project produces a WAR artifact named `vprofile-v2.war`.

## Jenkins pipeline

The `Jenkinsfile` defines these stages:

1. **Fetch code:** checks out the configured VProfile Git repository.
2. **Build:** runs the Maven build and archives the generated WAR.
3. **Unit tests:** executes the project's JUnit tests.
4. **Integration verification:** runs Maven verification.
5. **Checkstyle:** generates a code-style report.
6. **SonarQube:** runs code analysis and waits for the configured Quality Gate.
7. **Nexus:** publishes the WAR and its POM to the configured Nexus repository.

The Jenkins pipeline expects the required JDK and Maven tool installations, Jenkins plugins, SonarQube configuration, Nexus endpoint, and credential IDs to be configured on the Jenkins controller. These external integrations are defined in the pipeline but are not simulated by GitHub Actions.

> **Pipeline configuration note:** The current Jenkinsfile checks out `https://github.com/hkhcoder/vprofile-project.git` from its `main` branch. Change that URL and branch if Jenkins should build a different source repository.

## Automated GitHub Actions validation

The GitHub Actions workflow is a separate, self-contained validation of the source code stored in this repository. On pushes and pull requests targeting `main`, it:

- Sets up Java 11 and Maven dependency caching.
- Runs `mvn clean verify`, including the repository's existing JUnit tests.
- Confirms that the non-empty WAR artifact `target/vprofile-v2.war` was generated.

The latest successful workflow run completed **9 tests with 0 failures and 0 errors**, and packaged the WAR successfully. GitHub Actions does not connect to the Jenkins controller, SonarQube server, or Nexus repository.

## Run the Maven build locally

Requirements:

- JDK 11 or compatible
- Maven 3

Run from the repository root:

```bash
mvn clean verify
```

The generated artifact is:

```text
target/vprofile-v2.war
```

## Database

The repository includes SQL database dumps:

The public dumps intentionally contain schema and role definitions only. User records, personal details, and password hashes have been removed. Create a local test account through the application's registration flow after importing the schema.

- `src/main/resources/db_backup.sql`
- `src/main/resources/accountsdb.sql`

Import the appropriate dump into a prepared MySQL database. For example:

```bash
mysql -u <user_name> -p accounts < src/main/resources/db_backup.sql
```

Review the application's database connection settings in `src/main/resources/application.properties` before running it.

## Main repository files

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── ansible/
│   ├── site.yml
│   └── vpro-app-setup.yml
├── src/
│   ├── main/
│   └── test/
├── vagrant/
├── Jenkinsfile
├── pom.xml
└── README.md
```
