# MathFlow-Assistant

A mobile chat application with a Next.js API, Supabase persistence and OpenRouter model integration, organized as an npm workspace.

Based on [SouravGRoy/Mathgpt](https://github.com/SouravGRoy/Mathgpt). The original documentation is preserved in [README.original.md](README.original.md).

## Technology

Expo and React Native for mobile, Next.js for the API, Supabase PostgreSQL and OpenRouter.

## Getting started

Prerequisites include Node.js and npm. Some integrations require separate service accounts and credentials.

Run npm install at the repository root. Configure apps/api/.env.local with SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY and OPENROUTER_API_KEY. Configure the mobile API base URL through EXPO_PUBLIC_API_BASE_URL or apps/mobile/app.json. Run npm run api:dev and npm run mobile:start in separate terminals.

## Project guide

The apps/mobile directory holds the client, apps/api holds server routes and supabase/migrations contains database SQL. The original guide provides environment examples and migration instructions. Keep service-role and model API keys on the server.

## Development and deployment

Review the scripts in package.json for the available development, build and maintenance commands. Configure environment variables on the deployment platform and keep secrets out of version control. Client-exposed environment variables should contain only values intended for browsers or mobile apps.

The repository is a copy of an existing project. Features and external integrations have not been independently validated in this copy. Test authentication, permissions, integrations and database changes in a separate development environment before production use.

## Attribution and license

Source: [SouravGRoy/Mathgpt](https://github.com/SouravGRoy/Mathgpt). No license file was identified in the source repository. Check the original project's permissions before reuse or redistribution.
