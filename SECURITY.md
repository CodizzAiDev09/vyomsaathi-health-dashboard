# Security Policy

This project is a static, client-side prototype. It has no server, account system, database, or backend API.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting for this repository. Do not open a public issue for a security problem.

## Data handling

- Do not enter real patient, crew, or mission data.
- Web Serial access requires a user-initiated port selection and is never automatic.
- Sensor readings stay in the browser and are not uploaded by this project.
- AI assistant availability depends on the host page environment; the app also works with its local rule-based fallback.

## Scope

The most useful reports are about unexpected network access, unsafe input handling, broken Web Serial permission flow, or misleading medical claims introduced into the interface.
