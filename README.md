# UC1 - First Name Validation

**Feature branch:** `feature/uc1-first-name`  
**Author:** Dheeraj Buchha

## Requirement

The first name entered during registration must:

1. Start with a capital letter.
2. Contain only alphabetic characters.
3. Have a minimum length of three characters.

## Regex

```regex
^[A-Z][a-zA-Z]{2,}$
```

| Part | Meaning |
| :--- | :--- |
| `^[A-Z]` | The first character must be an uppercase letter. |
| `[a-zA-Z]{2,}` | At least two more letters, uppercase or lowercase. |
| `$` | The complete input must match. |

## Examples

| Input | Result | Reason |
| :--- | :--- | :--- |
| `Dheeraj` | Valid | Capital letter and seven characters. |
| `dheeraj` | Invalid | Starts with a lowercase letter. |
| `Dh` | Invalid | Fewer than three characters. |
| `Dheer@j` | Invalid | Contains a special character. |
| `Dhe123` | Invalid | Contains digits. |
| `null` | Invalid | Null input is rejected. |

## Test Coverage

`UserRegistrationTest` contains five UC1 tests:

- A valid first name returns `true`.
- A lowercase first name returns `false`.
- A name shorter than three characters returns `false`.
- A name with special characters or digits returns `false`.
- A null first name returns `false`.

## Run This Branch

```bash
git checkout feature/uc1-first-name
./mvnw test
```

On Windows:

```powershell
git checkout feature/uc1-first-name
.\mvnw.cmd test
```

## Author

**Dheeraj Buchha**
