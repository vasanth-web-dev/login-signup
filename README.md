# Keystone: Login and Signup Form UI

A responsive, frontend-only authentication interface built with HTML5, CSS3 and Vanilla JavaScript.

## Features
- Login, signup and forgot-password interfaces without page reloads
- Real-time and on-submit validation with field-specific messages
- Password visibility toggles and a five-level strength meter
- Remember Me preference saved in LocalStorage
- Keyboard-friendly, labelled controls and reduced-motion support

## Technologies
HTML5, CSS3, JavaScript (ES6+). No libraries, build step or CDN.

## Screenshots
| Login | Signup on mobile |
|---|---|
| ![Login](assets/login.png) | ![Signup](assets/signup-mobile.png) |

## Structure
    login-signup-form/
    ├── index.html   structure of all three forms
    ├── style.css    layout, states, animation, breakpoints
    ├── script.js    validation and interactions
    ├── assets/      screenshots
    └── README.md

## Run it
Open `index.html` in a modern browser.

## How it works
HTML defines the fields, CSS styles their states (`.invalid`, `.valid`), and JavaScript connects them.

- **Validation:** each field ID maps to a function returning an error message or an empty string. It runs on input, on blur and on submit. `preventDefault()` stops the page from submitting.
- **Visibility:** the eye button switches the input `type` between `password` and `text`.
- **Strength:** five rules are counted, as below.

## Validation rules
| Field | Rule |
|---|---|
| Full name | 3+ characters; letters with single spaces, hyphens, apostrophes or full stops |
| Email | Required, `name@domain.tld` format |
| Login password | 8+ characters |
| Signup password | 8+ characters, uppercase, lowercase, number, special character |
| Confirm password | Required and must match |
| Terms | Must be accepted |

## Password strength
| Level | Criteria |
|---|---|
| Very Weak | 0 to 2 rules met |
| Weak | 3 rules met |
| Medium | 4 rules met |
| Strong | All 5 met |
| Very Strong | All 5 met and 12+ characters |

The meter checks composition only; it does not detect common or leaked passwords.

## Limitations
This is a demonstration, not an authentication system. No accounts are created, no emails are sent and there is no backend. Client-side validation can be bypassed, so a real product must validate and authenticate on a server.

## Push to GitHub
    git init
    git add .
    git commit -m "Add login and signup form UI"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/login-signup-form.git
    git push -u origin main

## Future improvements
Server-side authentication, a real Terms page, breached-password checks, a light theme.

## License
MIT License. Add a `LICENSE` file with your name and the year before publishing.

