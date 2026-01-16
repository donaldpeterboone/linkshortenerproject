# Agent Instructions

## ⚠️ CRITICAL REQUIREMENT ⚠️

**YOU MUST READ THE RELEVANT DOCUMENTATION FILES IN `/docs` BEFORE GENERATING ANY CODE.**

This is **NON-NEGOTIABLE**. Do not skip this step. Do not assume you know the standards. Every time you need to generate or modify code related to:
- **Authentication** → Read `/docs/authentication.md` FIRST
- **UI Components** → Read `/docs/ui-components.md` FIRST

**Failure to read the appropriate documentation file before coding will result in incorrect implementations that do not follow project standards.**

---

This file serves as the main entry point for AI coding assistants working on this Link Shortener project. All detailed coding standards, architectural decisions, and guidelines are organized in separate documentation files in the `/docs` directory.

## Project Overview

This is a modern link shortener application built with Next.js 16, React 19, TypeScript, Clerk authentication, Drizzle ORM, and Neon PostgreSQL database.

## Documentation Structure

**REMINDER: You MUST read the relevant documentation file BEFORE writing any code in these areas:**

- **[Authentication](/docs/authentication.md)** - Clerk authentication standards, protected routes, and redirect logic
- **[UI Components](/docs/ui-components.md)** - shadcn/ui component standards and usage guidelines


## Quick Reference

### Key Principles

1. **TypeScript First** - All code must be strongly typed with explicit types
2. **Server Components by Default** - Use React Server Components unless interactivity is needed
3. **Tailwind CSS** - All styling uses Tailwind utility classes
4. **Drizzle ORM** - Database operations use Drizzle's type-safe query builder
5. **Clerk Authentication** - All auth flows use Clerk's provided components and hooks

### File Structure

```
linkshortenerproject/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with Clerk provider
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── db/                    # Database layer
│   ├── index.ts          # Database connection
│   └── schema.ts         # Drizzle schema definitions
├── lib/                   # Utility functions
│   └── utils.ts          # Helper functions (cn, etc.)
├── public/               # Static assets
└── docs/                 # Agent instructions (detailed)
```

### Commands

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Making Changes

**WORKFLOW FOR EVERY CODE CHANGE:**

1. **🚨 READ DOCUMENTATION FIRST 🚨** - This is MANDATORY, not optional
   - Working with auth? → Read `/docs/authentication.md`
   - Working with UI? → Read `/docs/ui-components.md`
   - **DO NOT SKIP THIS STEP**
2. **Follow existing patterns** - Maintain consistency with established code patterns
3. **Type everything** - No implicit `any` types
4. **Test locally** - Verify changes work with `npm run dev`
5. **Check for errors** - Run `npm run lint` before completing work

**Remember: Reading the documentation is not a suggestion—it is a requirement for every code generation task.**

## Need Help?

If you're unsure about implementation details:
1. Check the relevant documentation file in `/docs`
2. Review existing similar implementations in the codebase
3. Follow Next.js 16 and React 19 best practices
4. Ensure TypeScript strict mode compliance
