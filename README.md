# RouteShare

A React ride-sharing application with ride discovery, profile, and chat interfaces. The repository contains a Vite frontend and Supabase client integration.

> This account contains several near-duplicate RouteShare repositories. This README documents this repository only; compare the variants before choosing a canonical project or pinning it.

## Features in the source

- Browse and search rides, including parsing basic “from … to …” and vehicle-type query patterns
- Ride, profile, rating, and chat interfaces
- Supabase client integration for authentication and application data
- Responsive UI components with motion effects

The search parser in `services/ai.ts` uses local string matching; this repository's `package.json` does not include the Google GenAI SDK. The previous Gemini-powered search description has therefore been removed.

## Technology

- React 18 and TypeScript
- Vite
- Supabase JavaScript client
- Framer Motion and Lucide React

## Run locally

### Prerequisites

- Node.js and npm
- A Supabase project configured for the application

Clone this repository and install its dependencies:

```bash
git clone https://github.com/subhampal713334-commits/routesh-re.git
cd routesh-re
npm ci
```

Create a root `.env` file with a Supabase URL and publishable client key for a project you control:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_key
```

The Vite configuration maps these values for the browser-side Supabase client. The source also contains fallback client configuration; verify that your local setup uses your intended Supabase project. Never put a Supabase service-role key or other server secret in a browser application.

Start the development server:

```bash
npm run dev
```

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Repository layout

```text
components/   Ride, chat, profile, and interaction UI
services/     Supabase data access and local search/geocoding helpers
App.tsx       Main application flow
types.ts      Application types
vite.config.ts
```

## Current documentation gaps

There are no screenshots or automated tests in this repository, and no production deployment URL is documented. Add screenshots and deployment details only after verifying the running application and its backend configuration.
