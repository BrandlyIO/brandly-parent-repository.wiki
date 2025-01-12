### Project Structure and Purpose**

The backend project is designed to handle RESTful API requests, manage application logic, and connect to a database. It follows a typical Spring Boot application structure:

* src/main/java: Contains application source code organized by packages.
* src/main/resources: Holds configuration files such as application.yml and banner files for environment-specific configurations.
* src/test/java: Includes unit and integration tests.

## Environment Setup Instructions

1. Java Development Kit (JDK):
Ensure Java 21 is installed. Verify installation with:
2. Gradle:
Gradle wrapper is included, so no manual installation is needed. Run Gradle commands using ./gradlew.
3. Database:

## Getting Started
Clone the repository:
git clone https://github.com/BrandlyIO/brandly-be.git

## Build Tool Usage
The project uses Gradle as its build tool. Below are the key commands:

* Build the project:
./gradlew build
* Run the project:
./gradlew bootRun
* Run tests:
./gradlew test

## How to Switch Profiles

* Profiles available: local, dev, prod.
To activate a specific profile, use the following command:

./gradlew bootRun -Dspring.profiles.active=_profile_

Replace _profile_ with local, dev, or prod.

## Dependencies in Use

* Spring Boot Starter Web
Provides RESTful endpoint support and enables the creation of web applications.
* PostgreSQL Driver
Facilitates connections to a PostgreSQL database.
* Spring Security
Prepares the application for authentication and security (currently disabled by default).
* Spring Boot Starter Test
Includes testing utilities for unit and integration tests.

