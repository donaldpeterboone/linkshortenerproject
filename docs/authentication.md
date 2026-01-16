# Authentication Standards

## Overview

This application uses **Clerk** exclusively for all authentication and user management. No other authentication methods should be implemented.

## Core Rules

### 1. Clerk Only
- **All authentication must use Clerk**
- Do NOT implement custom auth solutions
- Do NOT use NextAuth, Auth.js, or any other auth library
- Use Clerk's provided components, hooks, and utilities

### 2. Protected Routes
- `/dashboard` route is **protected** and requires authentication
- Users must be signed in to access `/dashboard`
- Implement protection using Clerk's middleware or auth checks

### 3. Redirects
- **Logged-in users** accessing `/` (homepage) → Redirect to `/dashboard`
- **Logged-out users** accessing `/dashboard` → Redirect to sign-in

### 4. Sign In/Sign Up
- Sign in and sign up **must launch as modals**
- Use Clerk's modal appearance mode
- Do not create separate sign-in/sign-up pages

## Implementation Guide

### Setup

```typescript
// app/layout.tsx - Wrap app with ClerkProvider
import { ClerkProvider } from '@clerk/nextjs';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body>{children}</body>
      </html>
    </ClerkProvider>
  );
}
```

### Protecting Routes

Use middleware to protect routes:

```typescript
// middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isProtectedRoute = createRouteMatcher(['/dashboard(.*)']);

export default clerkMiddleware(async (auth, req) => {
  if (isProtectedRoute(req)) await auth.protect();
});

export const config = {
  matcher: ['/((?!.*\\..*|_next).*)', '/', '/(api|trpc)(.*)'],
};
```

### Auth Checks in Components

```typescript
// Server Components
import { auth } from '@clerk/nextjs/server';

export default async function Page() {
  const { userId } = await auth();
  if (!userId) {
    // Handle unauthorized
  }
}

// Client Components
'use client';
import { useUser } from '@clerk/nextjs';

export default function Component() {
  const { isSignedIn, user } = useUser();
  // Use auth state
}
```

### Modal Sign In/Sign Up

```typescript
// Use SignInButton and SignUpButton components
import { SignInButton, SignUpButton } from '@clerk/nextjs';

<SignInButton mode="modal">
  <button>Sign In</button>
</SignInButton>

<SignUpButton mode="modal">
  <button>Sign Up</button>
</SignUpButton>
```

### Homepage Redirect Logic

```typescript
// app/page.tsx - Server Component
import { auth } from '@clerk/nextjs/server';
import { redirect } from 'next/navigation';

export default async function HomePage() {
  const { userId } = await auth();
  
  if (userId) {
    redirect('/dashboard');
  }
  
  return (
    // Landing page for logged-out users
  );
}
```

## Common Clerk Utilities

### Server-Side
- `auth()` - Get auth state in Server Components
- `currentUser()` - Get full user object
- `clerkClient` - Access Clerk's backend API

### Client-Side
- `useUser()` - Access user state
- `useAuth()` - Access auth state and helpers
- `useClerk()` - Access Clerk instance
- `SignIn`, `SignUp`, `UserButton` - Pre-built components

## Environment Variables

Required in `.env.local`:

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

## Best Practices

1. **Use Server Components** for auth checks when possible (better performance)
2. **Use middleware** for route protection (more secure)
3. **Modal mode** for sign-in/up (better UX)
4. **Type safety** - Clerk provides TypeScript types out of the box
5. **User metadata** - Store app-specific data in Clerk's user metadata

## DO NOT

- ❌ Create custom authentication logic
- ❌ Store passwords or auth tokens manually
- ❌ Use session cookies or JWT manually
- ❌ Create separate sign-in/sign-up pages (use modals)
- ❌ Implement your own protected route logic (use Clerk's middleware)
