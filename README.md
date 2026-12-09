# User Registration System with JUnit 5

**Author:** Dheeraj Buchha  
**Repository:** BL_JUnit_5

## Overview

The User Registration System is a Java application that validates user registration details with Regular Expressions (Regex). It follows Test-Driven Development (TDD) practices and uses JUnit 5 for unit testing.

The project is intentionally split across branches so that each use case can be reviewed and tested independently before the complete implementation is integrated on the `develop` branch.

## Git Branching Strategy

| Branch | Purpose |
| :--- | :--- |
| `main` | General project documentation (this README). |
| `develop` | Integrated implementation of the first four use cases (UC1 to UC4). |
| `feature/uc1-first-name` | First name validation and its JUnit tests. |
| `feature/uc2-last-name` | Last name validation and its JUnit tests. |
| `feature/uc3-email` | Email validation and its JUnit tests. |
| `feature/uc4-mobile-format` | Mobile number format validation and its JUnit tests. |
| `feature/uc5-password-rule1` | Password rule 1 (minimum 8 characters) validation and its JUnit tests. |

Every feature branch contains its own README describing the requirement, the regex used, the test coverage, and how to run that branch.

## Use Cases Covered

| Use Case | Description | Rules / Requirements |
| :--- | :--- | :--- |
| **UC 1** | First Name Validation | Starts with a capital letter and has a minimum of 3 characters (`^[A-Z][a-zA-Z]{2,}$`). |
| **UC 2** | Last Name Validation | Starts with a capital letter and has a minimum of 3 characters (`^[A-Z][a-zA-Z]{2,}$`). |
| **UC 3** | Email Validation | Matches mandatory components (`abc`, `bl`, `co`) and optional components (`xyz`, `in`) with precise `@` and `.` positions. |
| **UC 4** | Mobile Format Validation | Country code followed by a space and a 10-digit phone number (for example, `91 9919819801`). |
| **UC 5** | Password Validation - Rule 1 | Password must contain a minimum of 8 characters. |
| **UC 6** | Password Validation - Rule 2 | Password must contain at least one uppercase character. |
| **UC 7** | Password Validation - Rule 3 | Password must contain at least one numeric character. |
| **UC 8** | Password Validation - Rule 4 | Password must contain exactly one special character. |
| **UC 9** | Email Samples Verification | Accepts all valid email samples and rejects the invalid samples from the specification. |
| **UC 10** | Comprehensive JUnit Tests | Adds happy (successful validation) and sad (failed validation) JUnit test cases for all inputs. |
| **UC 11** | Parameterized Email Tests | Uses JUnit parameterized tests to validate multiple email entries dynamically. |

## Technologies Used

- **Language:** Java 17+
- **Testing Framework:** JUnit Jupiter 5.10.2
- **Build Tool:** Apache Maven
- **Version Control:** Git and GitHub

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Dheeraj-999/BL_JUnit_5.git
   cd BL_JUnit_5
   ```

2. Switch to the branch you want to review:

   ```bash
   git checkout develop
   ```

3. Run the test suite with the Maven wrapper:

   ```bash
   ./mvnw test
   ```

   On Windows:

   ```powershell
   .\mvnw.cmd test
   ```

## Author

**Dheeraj Buchha**
