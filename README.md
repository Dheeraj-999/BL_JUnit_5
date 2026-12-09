# UC3 - Email Validation

**Feature branch:** `feature/uc3-email`  
**Author:** Dheeraj Buchha

## What This Feature Adds

This branch adds email validation to the registration system. An email address
is accepted only when it has a local part, an `@` symbol, a domain, and a valid
top-level domain. Optional sub-domains and separators are supported so that
addresses such as `abc.xyz@bl.co.in` can be validated.

## Email Format

```regex
^[a-zA-Z0-9]+([._+-][a-zA-Z0-9]+)*@[a-zA-Z0-9]+(\.[a-zA-Z]{2,4}){1,2}$
```

Breakdown:

- `[a-zA-Z0-9]+` - the local part starts with letters or digits.
- `([._+-][a-zA-Z0-9]+)*` - optional separators (`_`, `.`, `+`, `-`) followed by more characters.
- `@` - exactly one `@` symbol.
- `[a-zA-Z0-9]+` - the domain name.
- `(\.[a-zA-Z]{2,4}){1,2}` - one or two dot-separated top-level domains.

## Positive Cases

- `abc@bl.co`
- `abc.xyz@bl.co.in`
- `abc+xyz@bl.co`

## Negative Cases

- `abc.xyzbl.co.in` - missing `@`
- `abc@` - missing domain
- `abc@bl` - missing top-level domain
- `null` - null input

## Tests

`UserRegistrationTest` contains four UC3 tests, including a null check and
multi-assertion tests for valid and malformed addresses. The UC1 and UC2 tests
continue to run on this branch.

## Commands

```bash
git checkout feature/uc3-email
./mvnw test
```

## Author

**Dheeraj Buchha**
