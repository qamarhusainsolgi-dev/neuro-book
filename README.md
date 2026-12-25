# NeuroBooks

NeuroBooks is a web application for a digital reading and learning experience. The project is built with React, TypeScript and Vite, with Supabase used for backend capabilities and an AI chat feature.

## Technology

- React + TypeScript
- Vite
- Tailwind CSS and shadcn/ui
- Supabase (database and server-side functions)
- Vitest and ESLint

## Run locally

```bash
npm install
npm run dev
```

## Quality checks

```bash
npm run lint
npm test
npm run build
```

## Environment configuration

Create a local `.env` file using the variable names required by the application. Never commit real credentials. Use GitHub Actions secrets or your hosting provider's environment-variable settings for deployment.

## Project status

This repository contains the application source. Authentication, database access policies, AI usage, and any purchase-related flows should be tested in the intended deployment environment before production use.

## Security

Do not put service-role keys, private API tokens, or other secrets in client-side variables. Rotate any credentials that may have been committed previously.