# Setup & Installation

## Prerequisites

Before setting up CrowdUp, ensure you have the following installed:

- **Node.js** 20 or higher
- **npm** or **Bun** package manager
- **Git** for version control
- **PostgreSQL** (via Supabase)
- A **Supabase** account (free tier available)

## Environment Configuration

### 1. Clone the Repository

```bash
git clone https://github.com/CrowdUp-org/CrowdUp.git
cd CrowdUp
```

### 2. Install Dependencies

```bash
npm install
# or
bun install
```

### 3. Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Google OAuth Configuration
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:3000/api
```

## Running Locally

### Development Server

```bash
npm run dev
# or
bun dev
```

The application will be available at `http://localhost:3000`

### Database Setup

For database migrations and schema setup, see the Supabase documentation in this wiki.

## TypeScript Configuration

The project uses strict TypeScript. Ensure your IDE is configured properly:

- Use TypeScript 5.0 or higher
- Enable strict mode in `tsconfig.json`
- Install recommended VS Code extensions

## Troubleshooting

**Port 3000 already in use?**
```bash
npm run dev -- -p 3001
```

**Supabase connection issues?**
- Verify environment variables are correct
- Check Supabase project settings
- Ensure your IP is whitelisted (if applicable)

For more support, see [[Deployment & DevOps]] for production setup.