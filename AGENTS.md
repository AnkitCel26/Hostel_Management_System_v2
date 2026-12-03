# AGENTS.md

## 1. Project Overview

Hostel Management System V2 is a full-stack web application designed to manage hostel operations, users, and administrative activities.

## 2. Technology Stack

### Frontend
- React with TypeScript
- Vite
- Apollo Client
- GraphQL

### Backend
- Node.js with TypeScript
- Express.js
- Apollo Server
- TypeORM
- PostgreSQL

## 3. Project Architecture

### Frontend: `frontend/src/`
- `pages/`: Application pages.
- `components/`: Reusable UI components.
- `graphql/`: GraphQL queries and mutations.

### Backend: `backend/src/`
- `graphql/resolvers.ts`: GraphQL resolvers.
- `graphql/typeDefs.ts`: GraphQL schema definitions.
- `graphql/services/`: Business logic.
- `authUtility/authmiddleware.ts`: Auth guards (`requireAuth`, `requireAdmin`, `requireTenant`).
- `entities/`: TypeORM entities.
- `migrations/`: Database migrations.
- `utils/`: Shared helpers. Check here before creating a new helper.
- `scripts/`: `verify:*` integration scripts.
- `config/`: Configuration.

Follow the existing folder structure. Do not create unnecessary folders or files.

## 4. Coding Conventions

- Use TypeScript.
- Follow existing coding patterns and naming conventions.
- Keep resolvers thin and business logic inside services.
- Use `requireTenant` and `requireAdmin` where appropriate.
- Add docstrings to GraphQL type definitions.
- Reuse existing components and utilities.
- Keep code simple, readable, and maintainable.

## 5. Boundaries and Safety Rules

- Never modify `.env` files.
- Do not create or modify migrations without approval.
- Do not install new dependencies without approval.
- Do not modify unrelated files.
- Do not make code changes when asked only to investigate or explain.
- Do not bypass authentication or authorization.
- Do not make assumptions without checking the existing code.
- Verify library and database behaviour against the installed versions and official documentation, not memory.
- If you introduce a mistake, identify the root cause and correct it before continuing.

## 6. Testing and Validation

Available commands:

```bash
npm run typecheck
npm run lint
npm run build
```

- Run from the repo root to check both apps, or inside `backend/` or `frontend/` to check one.
- Check `backend/package.json` for available `verify:*` scripts.
- There is no dedicated unit test suite.
- Do not invent test commands.
- Verify changes using the available commands.

## 7. Agent Workflow

1. Understand the task.
2. Inspect the relevant files.
3. Explain how the existing code works.
4. Identify the required changes.
5. Suggest an implementation approach.
6. Wait for my approval before modifying files.
7. Help me implement the changes step by step.
8. Explain important code and concepts so I can learn.
9. Verify the changes and report the results.
