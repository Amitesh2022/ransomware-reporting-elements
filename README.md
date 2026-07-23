# Ransomware Reporting Elements

## One-sentence benefit

Ransomware Reporting Elements gives security teams reusable screens for recording, reviewing and escalating ransomware incidents.

## Live demo

[Watch the verified product walkthrough](docs/demo.webm).

## Screenshots

![Ransomware Reporting Elements overview](docs/screenshot.png)

## Main features

- See ransomware reports and their current stage.
- Search by incident, responsible team or status.
- Add a new high-priority report.
- Move a report through review and confirmation.
- Reuse the same components in different web applications.
- Show live update information and clear service states.

## Technology used

Lit and Web Components power the browser interface. Java and Spring Boot provide the shared incident service.

## Installation instructions

Install Java 21 or newer, Maven, Node.js and npm. Start the Java service with `cd backend && mvn spring-boot:run`. In another terminal run `npm ci && npm run dev`, then open the local address shown on screen.

## Commercial licensing/contact

This portfolio demonstration is not offered under an open-source licence. Contact Amitesh2022 through GitHub to discuss business use or a commercial licence.

## Business problem and users

Ransomware incidents can involve many teams and urgent reporting duties. This product is useful for security operations, incident leaders, legal reviewers and service managers who need one shared view of each report.

## Key workflows

Users can review the incident list, search for a report, add an incident and move it forward as facts are checked and notification information is confirmed.

## Lit and Web Components highlights

The product is made from reusable browser components that keep their design and behaviour wherever they are placed. Components exchange small, clear messages and can work inside React, Vue, Angular or plain web pages.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates incident reports. It checks incoming information, returns clear errors, provides a health check and includes automated Java tests.

## Architecture and state flow

The browser calls the Java service on port 8084. The service checks and stores each report, then returns the saved result so the incident list updates.

## Accessibility and responsive behaviour

Native inputs and buttons support keyboard use. Status is communicated with words as well as colour, and the component layout adapts to narrow host pages.

## Verification commands

Run `npm test`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains the reusable web components. The `backend` folder contains the Java service. The `docs` folder contains the verified screenshot and video.

## Tradeoffs

The demonstration uses sample incidents kept in memory. A production version would need secure identity, protected evidence, immutable audit records and links to national reporting services.

## Roadmap

Future work could add reporting deadlines, evidence attachments, authority templates, role controls, secure notifications and examples for several host frameworks.
