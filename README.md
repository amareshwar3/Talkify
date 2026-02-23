
# Talkify (Haskell Edition)

Welcome to Talkify, a modern web application built from scratch in Haskell. This project is a personal journey into building a real-world, full-stack app using functional programming principles and the Haskell ecosystem.

---

## Project Overview

Talkify is a community-driven platform where users can register, log in, create posts, comment, and join discussions. The project is split into two main parts:

- **Backend:** Haskell (Servant, Orville, Haxl, etc.)
- **Frontend:** Haskell (Hyperbole)

---

## Getting Started

For setup instructions, see the dedicated guides in each subproject:

- [Frontend Setup](./haskread-platform-ui/README.md)
- [Backend Setup](./haskread-platform-be/README.md)

![App Screenshot](image/demo_img.png)

---

## Key Features

- Secure authentication (email OTP, Google OAuth2)
- Modular API design (RESTful endpoints)
- Robust error handling and logging
- Data validation and input sanitization
- File uploads (images, docs, pdfs)
- Email notifications (Mailgun integration)
- Database migrations and seeding
- Unit and integration tests (tasty, tasty-wai)
- CI/CD with GitHub Actions
- Simple search and API versioning

---

## Architecture & Tech

- **Backend:** Haskell, Servant, Orville, Haxl, FastLogger, PostgreSQL
- **Frontend:** Haskell, Hyperbole
- **Other:** Docker, Dhall, GitHub Actions

---

## ER Diagram

![ER Diagram](haskread-platform-be/Wiki/erd.jpeg)

---

## Notes

- This project is for educational and demonstration purposes.
- Some features (rate limiting, analytics, notifications) are planned but not yet implemented.
- Documentation is a work in progress.

---

## About

Created and maintained by Amareshwar. For questions or collaboration, feel free to reach out or open an issue.
