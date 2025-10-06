# Next.js Authentication App

A full-stack authentication application built with Next.js 14, featuring secure user authentication, session management, and protected routes.

## Features

- **User Authentication**: Sign up and login functionality with email/password
- **Session Management**: Secure session handling using Lucia v3
- **Password Security**: Scrypt-based password hashing with random salts
- **Protected Routes**: Route protection with automatic redirects
- **SQLite Database**: Lightweight database with better-sqlite3
- **Server Actions**: Modern form handling with Next.js Server Actions
- **Progressive Enhancement**: Works with and without JavaScript

## Tech Stack

- **Framework**: Next.js 14
- **Authentication**: Lucia v3
- **Database**: SQLite with better-sqlite3
- **Password Hashing**: Node.js Crypto (scrypt)
- **Styling**: CSS

## Getting Started

### Prerequisites

- Node.js (18+)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Building for Production

```bash
npm run build
npm start
```

## Project Structure

```
├── actions/
│   └── auth-actions.js      # Server actions for auth operations
├── app/
│   ├── (auth)/              # Protected routes group
│   │   ├── layout.js        # Authenticated layout with logout
│   │   └── training/        # Protected training page
│   ├── layout.js            # Root layout
│   └── page.js              # Login/signup page
├── components/
│   └── auth-form.js         # Authentication form component
├── lib/
│   ├── auth.js              # Lucia session management
│   ├── db.js                # SQLite database setup
│   ├── hash.js              # Password hashing utilities
│   ├── training.js          # Training data queries
│   └── user.js              # User data queries
└── public/
    ├── images/              # Static images
    └── trainings/           # Training activity images
```

## How It Works

### Authentication Flow

1. **Sign Up**: User creates account with email/password → Password is hashed → User record created → Session established
2. **Login**: User submits credentials → Password verified → Session created
3. **Protected Access**: Session validated on protected routes → Redirects if unauthorized
4. **Logout**: Session invalidated → Cookie cleared → Redirect to login

### Database Schema

- **users**: Stores user credentials (id, email, hashed password)
- **sessions**: Manages active sessions (Lucia-managed)
- **trainings**: Sample training activities for authenticated users

### Security Features

- Scrypt password hashing with random salts
- Timing-safe password comparison
- HTTP-only session cookies
- Secure cookies in production
- Server-side session validation
- CSRF protection via Next.js

## Usage

### Creating an Account

1. Visit the home page
2. Click "Create an account"
3. Enter email and password (min 8 characters)
4. Submit to create account and auto-login

### Logging In

1. Visit the home page
2. Enter your credentials
3. Submit to access protected content

### Accessing Protected Content

Once authenticated, you can access the training activities page at `/training`.

## Development

The application uses Next.js Server Actions for all authentication operations, providing a seamless experience with progressive enhancement. Forms work even with JavaScript disabled.

## License

MIT
