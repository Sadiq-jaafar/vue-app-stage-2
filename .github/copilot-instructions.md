# AI Agent Instructions for Ticket Management App

## Project Overview

This is a Vue 3 ticket management application using Composition API and Vue Router. The app manages user authentication and per-user ticket workspaces with local storage persistence.

## Core Architecture

### Key Components

- Entry: `src/main.js` - Sets up Vue app, router with auth guards
- Pages: `src/pages/*.vue` - Route components with lazy loading
- Components: `src/components/*.vue` - Reusable UI components
- Lib: `src/lib/*.js` - Core utilities and services

### Data Flow

1. Authentication state stored in localStorage ('auth' key)
2. Route guards protect authenticated routes (`meta: { requiresAuth: true }`)
3. Components communicate via props down, events up
4. Toast notifications for user feedback (`Toast.vue`)

## Development Workflow

### Setup

```bash
npm install    # Install dependencies
npm run dev    # Start dev server
npm run build  # Production build
```

### Key Patterns

1. Authentication:

   - Use `auth.js` for login/signup/session management
   - Session expiry set to 6 hours
   - Example usage:

   ```js
   import { mockLogin, createUser } from "@/lib/auth";
   await mockLogin({ email, password });
   ```

2. Storage:

   - All data persisted in localStorage
   - Use `storage.js` utilities for consistent access
   - Namespaced by feature (auth, users, tickets)

3. Component Structure:
   - Pages: Full route views (`pages/*.vue`)
   - Components: Reusable UI elements (`components/*.vue`)
   - Modal/Toast: Global UI overlays

## Common Tasks

### Adding New Routes

1. Create page component in `src/pages/`
2. Add route in `main.js`:

```js
{
  path: '/route-path',
  component: () => import('./pages/Component.vue'),
  meta: { requiresAuth: true } // If needed
}
```

### User Authentication

- Check auth status: `isAuthenticated()`
- Get current user: `getSession()`
- Logout: `clearSession()`

### State Management

- Use Vue's Composition API (no Vuex/Pinia)
- Prefer component state for UI
- Use localStorage for persistence
- Components use props/events for communication

## Project-Specific Conventions

- Lazy-loaded routes for better initial load
- Toast notifications for user feedback
- Form validation with inline error messages
- Consistent error handling through auth/storage utils
- ARIA attributes for accessibility
