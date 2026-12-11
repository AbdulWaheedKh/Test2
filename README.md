# Contact Service Demo

A small Spring Boot microservice that exposes a contact lookup endpoint and registers with a Eureka service registry.

## Technology

- Java 11
- Spring Boot 2.4.0
- Spring Web
- Eureka Discovery Client
- Lombok
- Maven

## Configuration

- Service name: `contact-service`
- Default port: `9002`

## API

| Method | Path | Description |
|---|---|---|
| GET | `/contact/user/{userId}` | Retrieve sample contact data for a user ID |

The inspected implementation uses an in-memory sample list. It does not demonstrate durable database persistence.

## Run locally

1. Install JDK 11 and Maven.
2. Start a compatible Eureka server.
3. Configure the Eureka server URL for your environment.
4. Run `mvn spring-boot:run`.

## Status

A minimal service-discovery learning sample. Do not treat the in-memory data store as production persistence.