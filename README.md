# User Registration System - Develop Branch

**Author:** Dheeraj Buchha

## About This Branch

This is the `develop` branch of the User Registration System. It contains the
Maven project setup and the integrated implementation of the first four user
registration use cases:

- UC1 - First name validation
- UC2 - Last name validation
- UC3 - Email validation
- UC4 - Mobile number format validation

The remaining use case, UC5 (password rule 1), is developed on its own feature
branch and can be reviewed there before it is integrated.

## Project Layout

```text
.
├── .mvn/wrapper/maven-wrapper.properties
├── src
│   ├── main/java/com/bridgelabz/userregistration/UserRegistration.java
│   └── test/java/com/bridgelabz/userregistration/UserRegistrationTest.java
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Validation Rules Implemented

| Use Case | Field | Regex |
| :--- | :--- | :--- |
| UC1 | First name | `^[A-Z][a-zA-Z]{2,}$` |
| UC2 | Last name | `^[A-Z][a-zA-Z]{2,}$` |
| UC3 | Email | `^[a-zA-Z0-9]+([._+-][a-zA-Z0-9]+)*@[a-zA-Z0-9]+(\\.[a-zA-Z]{2,4}){1,2}$` |
| UC4 | Mobile | `^[0-9]{2}\\s[0-9]{10}$` |

Every validator rejects `null` input and uses `Pattern.matches` so that the
whole input must satisfy the rule.

## Running the Tests

Use the Maven wrapper so that the correct Maven version is downloaded
automatically.

On macOS or Linux:

```bash
./mvnw test
```

On Windows:

```powershell
.\mvnw.cmd test
```

## Related Branches

| Branch | Description |
| :--- | :--- |
| `main` | General project documentation. |
| `feature/uc1-first-name` | UC1 only, with a dedicated README and tests. |
| `feature/uc2-last-name` | UC1 and UC2, with a dedicated README. |
| `feature/uc3-email` | UC1 to UC3, with a dedicated README. |
| `feature/uc4-mobile-format` | UC1 to UC4, with a dedicated README. |
| `feature/uc5-password-rule1` | UC1 to UC5, with a dedicated README. |

## Author

Maintained by **Dheeraj Buchha**.
