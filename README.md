# Candidate Environment Check

This is a minimal Spring Boot application for verifying that a candidate's development environment can compile, test, start, and serve an HTTP request.

## Prerequisites

- Java 21
- Maven 3.9 or newer
- Preferred AI development tool
- Java Spring boot development platform of choice

Check the installed versions:

```shell
java -version
mvn -version
```

## Run the tests

```shell
mvn clean test
```

## Start the application

```shell
mvn spring-boot:run
```

The application listens on port 8080. In another terminal, verify the health endpoint:

```shell
curl -i http://localhost:8080/health
```

Expected response:

```json
{"status":"ok","message":"candidate environment is ready"}
```

Stop the application with `Ctrl+C`.

## AI tools

Candidates may use AI-powered development tools during the exercise. Please make sure your preferred AI tool is installed, configured, and available to use before the exercise begins. Verify that you can access it from the environment where you will complete the exercise.

