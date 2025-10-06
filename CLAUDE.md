# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 14 authentication application using Lucia for session management and better-sqlite3 for data persistence. The app demonstrates user authentication (signup/login/logout) with a protected trainings page.

## Development Commands

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run Next.js linter

## Architecture

### Authentication Flow

The app uses **Lucia v3** for session-based authentication with SQLite adapter:

1. **Session Creation**: `lib/auth.js:createAuthSession()` creates Lucia session and sets HTTP-only cookie
2. **Session Verification**: `lib/auth.js:verifyAuth()` validates session cookie, handles session refresh, and returns user/session data
3. **Session Destruction**: `lib/auth.js:destroySession()` invalidates session and clears cookie

### Database Schema

The SQLite database (`training.db`) contains three tables initialized in `lib/db.js`:

- **users**: `id`, `email` (unique), `password` (hashed with scrypt)
- **sessions**: `id`, `expires_at`, `user_id` (Lucia-managed)
- **trainings**: `id`, `title`, `image`, `description` (seeded on init)

### Password Security

Passwords use scrypt hashing with random salt (`lib/hash.js`):
- `hashUserPassword()` - Creates hash with format `{hash}:{salt}`
- `verifyPassword()` - Uses timing-safe comparison

### Server Actions Pattern

All authentication mutations use Next.js Server Actions (`actions/auth-actions.js`):
- `signup()` - Validates email/password, hashes password, creates user, creates session
- `login()` - Verifies credentials, creates session
- `logout()` - Destroys session
- Error handling includes SQLite constraint violations (duplicate emails)

### Route Protection

Protected routes use `verifyAuth()` to check authentication:
- Example: `app/(auth)/training/page.js` redirects to `/` if no user session
- Authenticated layout in `app/(auth)/layout.js` includes logout button

### Route Groups

- `app/(auth)/` - Protected routes with authenticated layout
- Root `app/` - Public routes (login/signup form)

### Form Handling

Uses React's `useFormState` hook for progressive enhancement:
- Server actions return `{ errors: {...} }` on validation failure
- Client component (`components/auth-form.js`) displays errors inline
- Mode switching between login/signup via `?mode=` query param

## Key Implementation Details

- Database connection is singleton export from `lib/db.js`
- User queries in `lib/user.js` use prepared statements
- Training data queries in `lib/training.js`
- All password operations use Node.js crypto module
- Session cookies auto-configure secure flag based on NODE_ENV
