# UC2 - Last Name Validation

**Feature branch:** `feature/uc2-last-name`  
**Author:** Dheeraj Buchha

## Goal

UC2 extends the registration validator with a last name check. The last name
follows the same format policy as the first name so that names stay consistent
across the application.

## Validation Policy

- The first letter must be uppercase.
- Only letters are allowed after the first letter.
- The total length must be at least three characters.
- `null` values are treated as invalid.

## Implementation

```java
private static final String LAST_NAME_REGEX = "^[A-Z][a-zA-Z]{2,}$";

public boolean validateLastName(String lastName) {
    if (lastName == null) {
        return false;
    }
    return Pattern.matches(LAST_NAME_REGEX, lastName);
}
```

## Accepted and Rejected Samples

| Sample | Expected |
| :--- | :--- |
| `Buchha` | Accepted |
| `buchha` | Rejected |
| `Bu` | Rejected |
| `B@chha` | Rejected |
| `Buchha123` | Rejected |
| `null` | Rejected |

## Tests Added on This Branch

The UC2 test group verifies a valid last name, a lowercase start, a name that
is too short, special characters, digits, and null input. The UC1 tests remain
in place and still pass.

```bash
./mvnw test
```

## Branch Relationship

- Parent branch: `feature/uc1-first-name`
- Next branch: `feature/uc3-email`

## Author

**Dheeraj Buchha**
