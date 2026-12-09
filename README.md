# UC5 - Password Validation, Rule 1

**Feature branch:** `feature/uc5-password-rule1`  
**Author:** Dheeraj Buchha

## Feature Summary

This branch introduces the first password rule for the user registration
system. At this stage the only requirement is length: a password must contain
at least eight characters. Later rules will add uppercase, numeric, and special
character requirements.

## Rule

> A password is valid when it contains eight or more characters.

## Regex

```regex
^.{8,}$
```

`^` and `$` anchor the match to the full password, `.` accepts any character,
and `{8,}` requires at least eight repetitions.

## Sample Passwords

| Password | Outcome | Why |
| :--- | :--- | :--- |
| `password123` | Valid | Eleven characters. |
| `12345678` | Valid | Exactly eight characters. |
| `pass` | Invalid | Only four characters. |
| `null` | Invalid | Null is rejected. |

## Code Added

```java
private static final String PASSWORD_RULE1_REGEX = "^.{8,}$";

public boolean validatePassword(String password) {
    if (password == null) {
        return false;
    }
    return Pattern.matches(PASSWORD_RULE1_REGEX, password);
}
```

## JUnit Coverage

Three tests cover UC5:

- Two valid passwords with eight or more characters.
- A password shorter than eight characters.
- A null password.

The complete UC1 to UC4 test suite is still present, so this branch runs all
twenty-three tests together.

## Verify Locally

```bash
git checkout feature/uc5-password-rule1
./mvnw test
```

## Author

**Dheeraj Buchha**
