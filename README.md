# Password Strength Checker

An interactive Python CLI that grades a password against five common policy rules, explains exactly what is missing, and suggests three strong alternatives.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-none-2ea44f?style=flat-square)

---

## Checks

| Rule | Test |
|---|---|
| Length | 12 characters or more |
| Uppercase | at least one `A–Z` |
| Lowercase | at least one `a–z` |
| Digit | at least one `0–9` |
| Special character | at least one of `@ $ ! % * ? & #` |

Scoring: 5 of 5 rules passed is strong, 3 or 4 is moderate, 0 to 2 is weak. Every failed rule comes with a specific fix, and three 16-character suggestions are generated with Python's `secrets` module (cryptographically secure).

## Usage

```bash
git clone https://github.com/rajul97/password-strength-checker.git
cd password-strength-checker
python password_checker.py
```

```
🔐 Please enter your password: summer2024

❌ Length (>=12 characters)
❌ At least one uppercase letter
✅ At least one lowercase letter
✅ At least one digit
❌ At least one special character (@$!%*?&#)

❌ Oops! Your password is WEAK. Time to level up! 😱
Here are some tips to improve it:
Increase the length to at least 12 characters.
Add at least one uppercase letter (e.g., A, B, C).
Use at least one special character (@, $, !, %, *, ?, &, #).

💡 Here are three strong password options you might like:
   Option 1: b2u1FYl4aoZjKRx6
   Option 2: A?yGErG%1jZgLn?L
   Option 3: sXuNgS7x7NwQFRZM
```

## Good to know

Rule-based checks are a starting point, not the whole story. `Password2024!` passes all five rules yet appears in breach lists. Current guidance ([NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html), [NCSC](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/three-random-words)) favours length, passphrases like "three random words", and checking against known-breached passwords over complexity rules.

## Roadmap

- [ ] Breached-password check with the Have I Been Pwned k-anonymity API
- [ ] Entropy estimate using [zxcvbn](https://github.com/dropbox/zxcvbn)
- [ ] Hidden input with `getpass`

---

[Rajul Gupta](https://github.com/rajul97) · MSc Cybersecurity, UWTSD London
