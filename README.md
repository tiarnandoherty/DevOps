
# Simple Calculator - DevOps Project
Student ID: L00191553
Student Name: Tiarnan Doherty
## Project Overview
A simple Java calculator application developed
as part of the DevOps module at ATU Donegal.

## Features
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero handling

## Technologies
- Java
- Maven
- JUnit 5
- JaCoCo
- GitHub Actions
- GitHub Dependabot
- Github CodeQL

## Branching Strategy
This project follows GitHub Flow.

- main: Stable application branch.
- feature/*: Individual development features.
- Bug fixes are developed on separate branches.
- All changes are submitted through pull requests.
- Automated tests are run before merging.

## Building the project
To build the application, run:
`mvn clean package`
## Testing
JUnit 5 is used for automated unit testing.
The test Suite covers:
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero handling
To execute these tasks, run:
`mvn clean test`

## Code Coverage
JaCoCo is used to generate code coverage reports.
TO generate report, run:
`mvn clean verify`#
The coverage report is generated in:
target/site/jacoco/index.html

## Continuous Integration
GitHub Actions automatically builds the application
and executes the unit test suite.

## Security
Repository security is managed using:
- Dependabot
- CodeQL
- Branch protection
