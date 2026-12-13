
# AGENTS.md

## Project Context

We are developing an academic project at EMSI:

Exam Management and Scheduling Application.

Team: 3 students.

## Technologies

- Frontend: React
- Backend: Laravel / PHP
- Database: MySQL or PostgreSQL (to be confirmed)
- API: REST
- Version control: Git / GitHub

## Project Documentation

Before implementing features, consult:

- docs/Cahier_des_charges_revise.docx
- docs/Document1.pdf

These documents contain the project requirements and
Merise analysis/design diagrams.

## Functional Scope

The application manages:

- Users, roles and permissions
- Students, teachers, groups and modules
- Classrooms and their capacities
- Examination sessions
- Exams and scheduling
- Classroom and supervisor assignments
- Teacher availability
- Scheduling conflict detection
- Publication and consultation of schedules
- PDF export

## Business Rules

Respect the following constraints:

- A classroom cannot host overlapping exams.
- Students cannot have overlapping exams.
- Teachers cannot supervise overlapping exams.
- Unavailable teachers cannot be assigned.
- Classroom capacity must accommodate students.
- An examination schedule must satisfy required
  conditions before publication.

## Architecture

Frontend:
- React components
- React Router
- API integration

Backend:
- Laravel controllers
- Form Requests
- Services for business logic
- Policies for authorization
- Eloquent models and migrations

## Design Methodology

We use Merise 1 and Merise 2.

Do not introduce UML diagrams into our academic
design documentation.

Keep database design and process design consistent
with the provided Merise documents.

## Development Rules

- Understand the existing code before modifying it.
- Avoid unnecessary complexity.
- Use clean, maintainable code.
- Validate data on the backend.
- Never rely only on frontend validation.
- Avoid duplicating business logic.
- Explain important technical decisions.
- Do not implement features outside the agreed scope
  without discussing them first.

## Working Method

Before implementing a major feature:

1. Analyze the requirements.
2. Identify affected entities and relationships.
3. Propose an implementation plan.
4. Wait for approval before major changes.
5. Implement incrementally.
6. Test the implementation.
7. Explain what changed.
