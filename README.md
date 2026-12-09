# UC4 - Mobile Number Format Validation

**Feature branch:** `feature/uc4-mobile-format`  
**Author:** Dheeraj Buchha

## Purpose

UC4 validates an Indian-style mobile number that is written with a two-digit
country code, a single space, and a ten-digit phone number.

A correctly formatted example is:

```text
91 9919819801
```

## Regex Used

```regex
^[0-9]{2}\s[0-9]{10}$
```

The regex enforces three things:

1. Exactly two digits for the country code.
2. Exactly one whitespace character after the country code.
3. Exactly ten digits for the phone number.

## Validation Matrix

| Input | Valid? | Explanation |
| :--- | :--- | :--- |
| `91 9919819801` | Yes | Two-digit code, space, ten digits. |
| `919919819801` | No | The required space is missing. |
| `91 991981980` | No | Only nine digits are present. |
| `91 99198198012` | No | Eleven digits are present. |
| `null` | No | Null input is rejected. |

## Test Suite

Five tests were added for UC4: one positive case and four negative cases
(missing space, too few digits, too many digits, and null). All earlier UC1 to
UC3 tests are retained.

## How to Execute

```bash
git checkout feature/uc4-mobile-format
./mvnw test
```

Windows PowerShell:

```powershell
git checkout feature/uc4-mobile-format
.\mvnw.cmd test
```

## Integration Note

The `develop` branch points to this same implementation, because UC1 to UC4
form the integrated baseline of the project.

## Author

**Dheeraj Buchha**
