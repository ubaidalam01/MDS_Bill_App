# Project Blueprint: Billing Management App

This file serves as a blueprint for the Billing Management Application project to facilitate re-initialization or documentation on platforms like Replit.

## Project Overview

This is a monorepo project containing the backend API server, the main frontend billing application, a mockup sandbox for prototyping, and shared libraries (API client, OpenAPI spec, Zod schemas, and database ORM).

## Directory Structure

```text
.
├── artifacts/
│   ├── api-server/         # Backend API (TypeScript)
│   ├── billing-app/        # Frontend Application (React/Vite)
│   └── mockup-sandbox/     # Prototyping Sandbox
├── lib/
│   ├── api-client-react/   # Generated API Client
│   ├── api-spec/           # OpenAPI Specification
│   ├── api-zod/            # Zod Schemas
│   └── db/                 # Database Layer (Drizzle ORM)
└── scripts/                # Utility scripts
```

## Technology Stack

- **Language:** TypeScript
- **Frontend:** React, Vite
- **Backend:** Node.js (assumed from `api-server`)
- **API Spec:** OpenAPI (Swagger)
- **Database:** Drizzle ORM
- **Validation:** Zod
- **Tooling:** pnpm (workspace support), Turborepo (implied by monorepo structure)

## Setup Instructions

1. **Prerequisites:**
   - Ensure `pnpm` is installed (`npm install -g pnpm`).
   - Node.js version management (e.g., nvm).

2. **Installation:**
   From the root directory, run:
   ```bash
   pnpm install
   ```

3. **Running the Applications:**
   - **Backend API:** Navigate to `artifacts/api-server` and run the development/build script.
   - **Frontend App:** Navigate to `artifacts/billing-app` and run `pnpm dev`.

## Key Configuration Files

- `pnpm-workspace.yaml`: Defines the monorepo workspace.
- `tsconfig.base.json`: Base TypeScript configuration.
- `lib/api-spec/openapi.yaml`: Central API definition.
- `lib/db/drizzle.config.ts`: Database configuration.
