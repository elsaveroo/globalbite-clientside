# Global Bite Frontend

## Overview

Global Bite is a culinary discovery platform for travelers that uses artificial intelligence to generate personalized food recommendations. This repository contains the frontend application. It communicates with the Global Bite backend API and provides the complete user interface for searching, exploring, and saving food recommendations.

## Technology Stack

The application is built using the following technologies.

1. Next.js 15 using the App Router, combined with TypeScript
2. Tailwind CSS with a custom design token system
3. TanStack Query for server data caching and state management
4. Zustand with persistence for storing user preferences across sessions
5. Lucide React for icons

## Requirements

Before running the project locally, make sure the following requirements are met.

1. Node.js version 18.18 or newer, version 20 or newer is recommended
2. The Global Bite backend API must be running and reachable

## Running the Project Locally

Follow the steps below to run the application on your own computer.

Step one, install all dependencies.

```bash
npm install
```

Step two, set up the environment file.

```bash
cp .env.local.example .env.local
```

Open the newly created `.env.local` file and adjust the value of `NEXT_PUBLIC_API_URL` so that it points to the address of your backend server.

Step three, start the application in development mode.

```bash
npm run dev
```

The application can then be opened at `http://localhost:3000`.

To build and run the application in production mode, use the following commands.

```bash
npm run build
npm run start
```

## Recommendation Mode Selection Logic

The application automatically selects a recommendation strategy for each user based on the following order of priority.

1. If the user already has favorite foods saved, the application uses the Cross City mode, which recommends similar dishes in a new destination city
2. If the user has no favorites but has set taste preferences, the application uses the mode based on taste tags
3. If neither condition is met, the application falls back to showing the most popular dishes

The active mode is always displayed to the user on the recommendation page.

## Authentication Notes

The original project brief did not include dedicated authentication endpoints. Authentication is therefore implemented through an abstracted client layer located at `src/lib/auth/auth context.tsx`, which manages sessions and keeps the entire flow functional. When the backend exposes its own authentication endpoints, the internal logic of this layer can simply be replaced with calls to those endpoints, and the rest of the application will continue to work without further changes.

## Data Persistence

The application stores certain information in the browser using Zustand with persistence enabled. This includes the user's taste profile, selected taste tags, favorite foods, the most recently viewed destination, and recommendation history.
