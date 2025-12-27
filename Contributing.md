# Contributing to CrowdUp

Want to help build CrowdUp? This guide walks you through setting up your development environment, understanding the codebase, making changes, and submitting your work.

---

## Table of Contents

1. [Welcome Contributors](#welcome-contributors)
2. [Code of Conduct](#code-of-conduct)
3. [Getting Started](#getting-started)
4. [Development Environment Setup](#development-environment-setup)
5. [Project Structure Overview](#project-structure-overview)
6. [Making Changes](#making-changes)
7. [Testing Your Changes](#testing-your-changes)
8. [Commit Messages](#commit-messages)
9. [Submitting a Pull Request](#submitting-a-pull-request)
10. [Development Conventions](#development-conventions)
11. [Getting Help](#getting-help)

---

## Welcome Contributors

CrowdUp is built by and for the community. We welcome contributions from everyone — whether you're:

- **New to open source** — We'll guide you through the process
- **Experienced developer** — Help us build awesome features
- **Designer** — Improve UI/UX
- **Documentation writer** — Help us explain things better
- **Bug reporter** — Found an issue? Report it!

### Types of Contributions

- **Code** — Features, bug fixes, performance improvements
- **Documentation** — Improving guides, adding examples
- **Bug reports** — Found something broken? Let us know
- **Feature suggestions** — Ideas for new features
- **Testing** — Help us catch bugs before release

---

## Code of Conduct

All contributors are expected to follow our Code of Conduct:

✅ **Do:**
- Be respectful and inclusive
- Welcome people of all backgrounds and experience levels
- Provide and accept constructive feedback gracefully
- Focus on what's best for the community

❌ **Don't:**
- Engage in harassment or discrimination
- Post spam or promotional content
- Share others' private information without consent
- Act in any way that violates laws or platform policies

**Violation?** Report to maintainers privately. We take all reports seriously.

---

## Getting Started

### Prerequisites

Before you begin, make sure you have:

- **Git** — Version control ([install](https://git-scm.com/downloads))
- **Node.js 18+** — JavaScript runtime ([install](https://nodejs.org/))
- **npm** — Package manager (comes with Node.js)
- **GitHub account** — To fork and submit PRs
- **Code editor** — VS Code recommended ([download](https://code.visualstudio.com/))

### Quick Start (5 minutes)

1. **Fork the repository**
   - Go to [CrowdUp GitHub](https://github.com/CrowdUp-org/crowdup)
   - Click "Fork" (top right)
   - This creates a copy under your account

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/crowdup.git
   cd crowdup
   ```

3. **Add upstream remote** (to sync with main project)
   ```bash
   git remote add upstream https://github.com/CrowdUp-org/crowdup.git
   ```

4. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

5. **Install dependencies**
   ```bash
   npm install
   ```

6. **Run development server**
   ```bash
   npm run dev
   ```
   - Open http://localhost:3000 in your browser

---

## Development Environment Setup

### System Setup

1. **Install required tools:**
   - **Git:** https://git-scm.com/downloads
   - **Node.js 18+:** https://nodejs.org/
   - **npm:** Comes with Node.js

2. **Verify installation:**
   ```bash
   node --version
   npm --version
   git --version
   ```

### Clone the Repository

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/crowdup.git

# Navigate to project
cd crowdup

# Add upstream (original repo)
git remote add upstream https://github.com/CrowdUp-org/crowdup.git
```

### Install Dependencies

```bash
npm install
```

This installs all required packages from `package.json`.

### Environment Variables

Create a `.env.local` file in the project root with:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_SECRET_KEY=your-secret-key
```

**Where to get these:**
1. Go to [Supabase](https://supabase.com)
2. Create a project (or use existing one)
3. Go to Settings → API
4. Copy the URLs and keys
5. Paste into `.env.local`

> **Note:** Never commit `.env.local` to Git! It contains secrets.

### Start Development Server

```bash
npm run dev
```

Open http://localhost:3000 in your browser. Changes auto-reload!

### Build for Production

```bash
npm run build
npm start
```

---

## Project Structure Overview

CrowdUp is a **Next.js 15 App Router** application. Here's the structure:

```
crowdup/
├── src/
│   ├── app/                    # App Router pages
│   │   ├── page.tsx            # Homepage feed
│   │   ├── layout.tsx          # Main layout
│   │   ├── api/                # API routes
│   │   ├── auth/               # Authentication pages
│   │   ├── profile/            # User profiles
│   │   ├── posts/              # Post details
│   │   ├── messages/           # Messaging UI
│   │   └── ...                 # Other pages
│   ├── components/             # React components
│   │   ├── PostCard.tsx        # Post display
│   │   ├── ui/                 # shadcn/ui components
│   │   └── ...                 # Other components
│   ├── contexts/               # React contexts
│   │   └── AuthContext.tsx     # Auth state
│   ├── hooks/                  # Custom React hooks
│   ├── lib/                    # Utility functions
│   │   ├── supabase.ts         # Supabase client
│   │   ├── auth.ts             # Auth helpers
│   │   ├── algorithm.ts        # Feed ranking logic
│   │   ├── messaging.ts        # Messaging utilities
│   │   └── ...                 # Other utilities
│   ├── styles/                 # Global styles
│   └── middleware.ts           # Auth middleware
├── public/                     # Static assets
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript config
├── next.config.ts              # Next.js config
└── supabase-schema.sql         # Database schema
```

### Key Files for New Contributors

- **[src/app/page.tsx](../src/app/page.tsx)** — Homepage feed, primary entry point
- **[src/lib/auth.ts](../src/lib/auth.ts)** — Authentication logic
- **[src/lib/supabase.ts](../src/lib/supabase.ts)** — Supabase client
- **[src/components/PostCard.tsx](../src/components/PostCard.tsx)** — Vote and engagement example
- **[src/lib/algorithm.ts](../src/lib/algorithm.ts)** — Feed ranking

### Architecture Quick Overview

```
┌─────────────────────────────────────┐
│      React Components (UI)          │  src/components/
├─────────────────────────────────────┤
│    Next.js Pages (App Router)       │  src/app/
├─────────────────────────────────────┤
│   Auth Context & Custom Hooks       │  src/contexts/, 
│                                     │  src/hooks/
├─────────────────────────────────────┤
│    Utility Functions & Logic        │  src/lib/
├─────────────────────────────────────┤
│   Supabase Client (Database)        │  Direct from client
└─────────────────────────────────────┘
```

**Data Flow:**
1. User interacts with React component
2. Component calls utility function (from `src/lib/`)
3. Utility function queries Supabase
4. Data updates component state
5. Component re-renders with new data

---

## Making Changes

### Creating a Branch

Always create a new branch for your work:

```bash
# Update main branch first
git fetch upstream
git checkout main
git merge upstream/main

# Create a new branch
git checkout -b feature/short-description
```

**Branch naming:**
- Feature: `feature/description` (e.g., `feature/add-voting`)
- Bug fix: `bugfix/description` (e.g., `bugfix/fix-login`)
- Documentation: `docs/description` (e.g., `docs/update-readme`)

### Making Code Changes

1. **Open your code editor** — VS Code recommended
2. **Navigate to the file** you want to change
3. **Make your changes** following [Development Conventions](#development-conventions)
4. **Save the file** — Editor should auto-format
5. **Test your changes** — See [Testing Your Changes](#testing-your-changes)

### Code Style

We use:
- **ESLint** — Catches errors automatically
- **Prettier** — Formats code automatically
- **TypeScript** — Type safety

Code is automatically formatted on save in most editors. If not:
```bash
npm run lint      # Check for errors
npm run lint:fix  # Auto-fix issues
```

---

## Testing Your Changes

### Manual Testing

1. **Start the development server:**
   ```bash
   npm run dev
   ```

2. **Open http://localhost:3000** in your browser

3. **Test your changes:**
   - Click around to verify functionality
   - Check console for errors (F12 → Console)
   - Test on mobile (F12 → Device toolbar)

4. **Test different scenarios:**
   - Logged in and logged out
   - Different screen sizes (desktop, tablet, mobile)
   - Different browsers (Chrome, Firefox, Safari)

### Automated Testing

We're building out test coverage. When available:

```bash
npm run test                 # Run all tests
npm run test -- --watch     # Watch for changes
npm run test -- --coverage  # Coverage report
```

### Linting

Check for code errors:

```bash
npm run lint       # Check for issues
npm run lint:fix   # Auto-fix issues
```

### Before You Submit

Checklist before pushing:

- ✅ Code compiles without errors (`npm run build`)
- ✅ No console errors when running dev server
- ✅ Feature works as expected
- ✅ Code is formatted (`npm run lint:fix`)
- ✅ TypeScript has no errors
- ✅ Tested on desktop and mobile
- ✅ No hardcoded secrets or credentials

---

## Commit Messages

Good commit messages help everyone understand your changes.

### Format

```
[type]: Brief description (50 chars max)

Optional longer description explaining:
- What changed and why
- How to test the changes
- Any breaking changes
```

### Examples

✅ **Good:**
```
feat: Add voting feature to posts

Users can now upvote/downvote posts to signal importance.
Votes update the feed ranking algorithm.
```

✅ **Good:**
```
fix: Resolve login button not responding on mobile
```

✅ **Good:**
```
docs: Update contributing guide with testing steps
```

### Types

- `feat:` — New feature
- `fix:` — Bug fix
- `docs:` — Documentation
- `style:` — Code style (formatting, missing semicolons)
- `refactor:` — Code reorganization (no behavior change)
- `perf:` — Performance improvement
- `test:` — Adding or updating tests
- `chore:` — Dependency updates, build config

### Push Your Changes

```bash
# Stage your changes
git add .

# Commit with message
git commit -m "feat: Add voting feature to posts"

# Push to your fork
git push origin feature/your-feature-name
```

---

## Submitting a Pull Request

### Before Submitting

1. **Fetch and merge latest main:**
   ```bash
   git fetch upstream
   git merge upstream/main
   ```

2. **Resolve any conflicts** if they exist

3. **Test thoroughly** — See [Testing Your Changes](#testing-your-changes)

4. **Push your branch:**
   ```bash
   git push origin feature/your-feature-name
   ```

### Create a Pull Request

1. **Go to the repository:** [CrowdUp GitHub](https://github.com/CrowdUp-org/crowdup)

2. **Click "Pull requests"** tab

3. **Click "New pull request"**

4. **Select branches:**
   - Base: `main` (CrowdUp-org/crowdup)
   - Compare: `feature/your-feature-name` (your-username/crowdup)

5. **Fill in PR details:**

   **Title:** Clear, descriptive title
   ```
   Add voting feature to posts
   ```

   **Description:** Explain your changes
   ```
   ## What does this PR do?
   Adds voting (upvote/downvote) functionality to posts.

   ## How to test?
   1. Start dev server
   2. Create a post
   3. Click upvote/downvote buttons
   4. Check votes are saved

   ## Related issues
   Fixes #123
   ```

6. **Click "Create pull request"**

### PR Best Practices

- **One feature per PR** — Keep PRs focused and reviewable
- **Explain your changes** — Help reviewers understand
- **Reference issues** — Use "Fixes #123" to auto-close issues
- **Respond to feedback** — Address reviewer comments
- **Keep it updated** — Rebase if main has new commits

### After Submission

- **Wait for reviews** — Maintainers will review your code
- **Address feedback** — Make requested changes
- **Re-request review** — After making changes
- **Merge** — Maintainer will merge when approved

---

## Development Conventions

Follow these patterns used throughout CrowdUp:

### API Client Calls (Supabase)

Client-side queries in components:

```typescript
// Example: Fetching posts
const { data: posts } = await supabase
  .from('posts')
  .select('*')
  .order('created_at', { ascending: false });
```

See `src/lib/supabase.ts` for the configured client.

### Auth Helpers

Always use auth helpers from `src/lib/auth.ts`:

```typescript
// Check if user is logged in
const userId = getCurrentUserId();

// Gate UI actions
if (!userId) {
  router.push('/auth/signin');
  return;
}
```

### Component Structure

Keep components focused:

```typescript
'use client';

import { useEffect, useState } from 'react';
import { supabase } from '@/lib/supabase';

export function MyComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    // Fetch data
  }, []);

  return (
    // JSX
  );
}
```

### Styling

Use Tailwind CSS and `cn()` utility:

```typescript
import { cn } from '@/lib/utils';

function MyComponent({ isActive }) {
  return (
    <div className={cn(
      'p-4 rounded-lg',
      isActive && 'bg-blue-500'
    )}>
      Content
    </div>
  );
}
```

### Database Types

Keep types synchronized with database:

- Update `src/lib/database.types.ts` when adding tables
- Use TypeScript interfaces for type safety
- Keep types in sync with Supabase schema

---

## Getting Help

### Questions About Contributing?

- **GitHub Discussions** — Ask the community
- **GitHub Issues** — Search for similar questions
- **Documentation** — Check [Home](Home.md) and linked docs

### Stuck on a Problem?

1. **Search existing issues** — Might already be solved
2. **Check related code** — See how similar features work
3. **Read error messages carefully** — They often explain the problem
4. **Use console.log() for debugging** — Check browser console (F12)
5. **Ask for help** — Create a discussion or comment on an issue

### Want to Learn More?

- **Project structure:** See [Project Structure Overview](#project-structure-overview)
- **Full dev docs:** Check `docs/` folder in repository
- **Architecture:** See copilot-instructions.md in repository
- **API docs:** See `API.md` in repository

---

## Additional Resources

- **Home:** [Home](Home.md)
- **Features:** [Features](Features.md)
- **GitHub:** [CrowdUp Repository](https://github.com/CrowdUp-org/crowdup)
- **Issue Tracker:** [CrowdUp Issues](https://github.com/CrowdUp-org/crowdup/issues)

---

**Thank you for contributing to CrowdUp! 🚀**

**Last updated:** December 2025
