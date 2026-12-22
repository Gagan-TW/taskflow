# ADR 0002: Use PostgreSQL as the database

## Status

Accepted

## Context

TaskFlow needs to store users, projects and tasks. These are linked: each task belongs to a project, and each project belongs to a user. Many users use the app at the same time, so the data must stay correct and safe.

## Decision

We will use PostgreSQL as the database for TaskFlow.

We chose it because:

- It stores data in tables that link to each other, which fits users, projects and tasks.
- It keeps data correct when many people use the app at the same time.
- It is free and open source.
- Our team has worked with it before.
  
## Consequences

### Benefits

- Users, projects and tasks stay linked, and the data stays correct.
- We can use SQL to search and filter tasks.

### Trade-offs

- Every developer must install PostgreSQL on their computer before they can run TaskFlow.
- Each developer must add their own database address to the .env file.