# CoachSense - Compassionate Accountability Platform

## Overview

CoachSense is a wellness accountability application that connects fitness coaches with their clients through AI-powered check-ins and compassionate support. The platform focuses on emotional wellbeing rather than just metrics, using gentle nudges and sentiment analysis to help users stay aligned with their health goals.

The application serves two user types:
- **Clients**: Complete daily check-ins about eating, movement, sleep, and mindset. Chat with an AI companion and write weekly reflections.
- **Coaches**: View client dashboard with status signals (doing_well, drifting, needs_support), access AI-generated insights about client progress.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state, local React state for UI
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style)
- **Animations**: Framer Motion for page transitions
- **Build Tool**: Vite with path aliases (@/, @shared/, @assets/)

The frontend follows a page-based architecture with protected routes based on user roles. Components are organized into pages, UI primitives (shadcn), and feature-specific components.

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **API Design**: REST endpoints defined in shared/routes.ts with Zod validation
- **Authentication**: Passport.js with local strategy, session-based auth using express-session with MemoryStore
- **Password Security**: scrypt hashing with timing-safe comparison

Routes are registered centrally in server/routes.ts. The server handles both API requests and serves the static frontend in production.

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: shared/schema.ts (shared between frontend and backend)
- **Migrations**: Drizzle Kit with `db:push` command
- **Tables**: users, daily_checkins, weekly_reflections, chat_messages

The schema uses Drizzle-Zod for automatic validation schema generation from database tables.

### AI Integration
- **Provider**: OpenAI via Replit AI Integrations
- **Model**: GPT-4o for all AI features
- **Features**:
  - Check-in analysis with sentiment detection
  - **KAI**: A compassionate AI chat companion named KAI
  - Coach prompt generation for client insights

AI responses use JSON mode for structured outputs where needed.

### Authentication & Authorization
- Session-based authentication with 30-day cookie expiration
- Role-based access control (client vs coach)
- Protected routes check authentication status via React Query

## External Dependencies

### Database
- PostgreSQL (connection via DATABASE_URL environment variable)
- Drizzle ORM for type-safe queries

### AI Services
- OpenAI API via Replit AI Integrations
- Environment variables: AI_INTEGRATIONS_OPENAI_API_KEY, AI_INTEGRATIONS_OPENAI_BASE_URL

### Session Storage
- MemoryStore for development (consider connect-pg-simple for production persistence)

### Key NPM Packages
- **UI**: @radix-ui primitives, lucide-react icons, class-variance-authority
- **Forms**: react-hook-form with @hookform/resolvers
- **Dates**: date-fns for date manipulation
- **Validation**: Zod for runtime type checking