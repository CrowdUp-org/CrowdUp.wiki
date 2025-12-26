# API & Architecture

## Application Architecture

### Frontend Architecture

**Framework:** Next.js 15 with App Router
**State Management:** React Context API + Custom Hooks
**Styling:** Tailwind CSS with shadcn/ui components
**Language:** TypeScript 5.0 (strict mode)

```
src/
  app/
    auth/        # Authentication routes
    posts/       # Post management pages
    companies/   # Company pages
    profile/     # User profile pages
  components/    # React components
  contexts/      # Context API providers
  hooks/         # Custom React hooks
  lib/          # Utility functions and helpers
```

### Backend Architecture

**Runtime:** Node.js 20
**Database:** PostgreSQL via Supabase
**ORM:** Drizzle ORM
**Authentication:** better-auth with JWT

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/session` - Get current session

### Posts
- `GET /api/posts` - List all posts with filtering
- `POST /api/posts` - Create a new post
- `GET /api/posts/:id` - Get post details
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post
- `POST /api/posts/:id/vote` - Upvote/downvote

### Companies
- `GET /api/companies` - List companies
- `GET /api/companies/:id` - Get company details
- `POST /api/companies/:id/verify` - Verify company
- `GET /api/companies/:id/analytics` - Get company analytics

### User Profile
- `GET /api/profile` - Get current user profile
- `PUT /api/profile` - Update profile
- `GET /api/profile/posts` - Get user's posts

## Database Schema

### Core Tables
- **users** - User accounts and profiles
- **posts** - User feedback and reports
- **companies** - Company information
- **votes** - Post voting system
- **company_responses** - Company replies to posts
- **notifications** - User notifications
- **connections** - Follow relationships

## Authentication Flow

1. User registers/logs in via email or Google OAuth
2. better-auth creates JWT token
3. Token stored in httpOnly cookie
4. Subsequent requests include token
5. Server validates token on protected routes

## Real-time Features

Implemented via Supabase Realtime subscriptions:
- Live post updates
- Real-time voting changes
- Instant notifications
- Live company responses

## Caching Strategy

- **Short-term (5 min):** Trending data, company metrics
- **Medium-term (1 hour):** User profiles, post lists
- **Long-term (24 hours):** Company verification status
- **Invalidation:** Automatic on data changes