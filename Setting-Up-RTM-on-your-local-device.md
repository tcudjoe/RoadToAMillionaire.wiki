Welcome to the setup instructions for RTM. Follow these steps to configure your development environment and get started with contributing to the project.

## Prerequisites

Before you begin, ensure that you have the following prerequisites installed on your machine:

- Java (min) version 17
- PostgreSQL (min) version 14
- Intellij Idea Ultimate
- Postman

### Clone the Repository

```bash
git clone https://github.com/tcudjoe/RoadToAMillionaire.git
cd RoadToAMillionaire
cd RTMWebApp (for frontend)
cd RTMWebAppApi (for backend)
```

### Environment Configuration Spring Boot

1. **Configuration File:**
   - Locate the resources directory.
   - Create your own properties file.
   - Add and modify the following settings
```bash
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.datasource.url=jdbc:postgresql://localhost:5432/[OWN DATABASE NAME]
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=[OWN SERVER USERNAME]
spring.datasource.password=[OWN SERVER PASSWORD]

debug=true
logging.level.org.springframework.web.cors=DEBUG
spring.jpa.properties.hibernate.globally_quoted_identifiers=true
spring.jpa.hibernate.ddl-auto=update
```

2. **Database Setup:**
   - Open pgAdmin 4.
   - Login with username and password.
   - Create a new database and name it however you like
   - Now your database is created 🎉

### Install Dependencies Angular

```bash
npm install
```

### Build the Project

```bash
# Use the build tool for your programming language to compile the project.
# For example, for Java projects using Maven, use:
mvn clean install
```

### Run the Application

   - Angular
```bash
ng serve
```
Visit `http://localhost:4200` in your browser to access the application.
   
- Spring Boot: in Intellij Idea, there are two buttons on the top right. One runs the project, the other runs the project in debug mode. (We advise you to always run in debug mode)


### Running Tests


### Contributing Guidelines

Before you start contributing to the project, please review our [contribution guidelines](./CONTRIBUTING.md).

### Need Help?

If you encounter any issues during the setup process, reach out to [tyra@hibera-agency.com](mailto:tyra@hibera-agency.com) for assistance.
