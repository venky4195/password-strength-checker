# Password Strength Checker

A lightweight Python command-line tool that evaluates the strength of a password and gives clear, actionable suggestions to make it more secure.

## Features
- **Length Validation:** Awards extra points for passwords with 12+ characters (minimum 8 recommended).
- **Character Variety Checks:** Scans for uppercase letters, lowercase letters, digits, and special characters.
- **Instant Feedback:** Displays a strength rating (`Weak`, `Moderate`, or `Strong`) along with specific tips for improvement.
- **Zero External Dependencies:** Uses only Python's built-in `re` (Regular Expressions) module.

## Prerequisites
- Python 3.x installed on your machine.

## How to Run

1. Clone this repository and open the folder:
   ```bash
   git clone https://github.com/venky4195/password-strength-checker.git
   cd password-strength-checker
   ```

2. Run the script in your terminal:
   ```bash
   python3 password_checker.py
   ```

## Example Usage
```text
Enter a password to test: Pass123

Password Strength: Weak
Suggestions to improve:
- Use at least 8 characters (12+ is best).
- Add at least one special character (e.g., !, @, #, \$).
```

## Future Improvements
- Add a check against common leaked passwords (e.g., `password123`, `qwerty`).
- Mask password input in the terminal using Python's `getpass` module.
## Author
- **Venkatesh** – [@venky4195](https://github.com)
