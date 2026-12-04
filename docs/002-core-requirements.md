## Core Requirements

### Web Application

A browser-accessible application that supports:

- User authentication and login.
- Health data entry and management.
- Dashboard and historical records.
- Data visualization and summaries.
- Editing and deleting existing records.

### Telegram Integration

Telegram will provide a convenient mobile interface without requiring a separate native application.

Initial functionality may include:

- `/input` — Start an interactive data-entry flow.
- `/fetch` — Retrieve health records or summaries.

The exact commands and interaction design can be refined during implementation.

Both the web application and Telegram interface must use the same backend API and database.

### Health Data

Initial data categories:

- Blood glucose
- Blood pressure
- Weight & BMI
- Uric acid

The data model should remain extensible so additional categories can be introduced later.