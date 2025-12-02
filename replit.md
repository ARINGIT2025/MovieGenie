# CineMatch - Smart Movie Recommendation System

## Overview

CineMatch is a full-stack web application that provides personalized movie recommendations with a cinematic, content-forward user experience. The application allows users to search for movies, view detailed information, get recommendations based on movie similarity, and manage a personal watchlist. Built with a modern React frontend and Express backend, it emphasizes visual design inspired by Netflix, IMDb, and Letterboxd aesthetics.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System:**
- React 18+ with TypeScript for type safety
- Vite as the build tool and development server
- Client-side routing using Wouter (lightweight React router)

**State Management:**
- TanStack Query (React Query) for server state management and caching
- Local React state for UI interactions
- Query invalidation strategy for watchlist mutations

**UI Component System:**
- Shadcn/ui component library (Radix UI primitives with custom styling)
- Tailwind CSS for utility-first styling with custom design tokens
- Theme system supporting light/dark modes via context provider
- Design tokens defined in CSS variables for consistent theming

**Design System:**
- Typography: Inter for UI/body text, Montserrat for display/headings
- Spacing: Tailwind spacing scale (2, 4, 6, 8, 12, 16, 20, 24)
- Cinematic dark-mode-first aesthetic with card-based layouts
- Movie poster aspect ratio: 2:3

**Key Frontend Features:**
- Movie search with autocomplete suggestions
- Responsive grid layouts (5 columns desktop, 3 tablet, 2 mobile)
- Modal-based movie detail view
- Horizontal carousel for recommendations
- Watchlist management with optimistic UI updates
- Hover states and smooth transitions throughout

### Backend Architecture

**Server Framework:**
- Express.js running on Node.js
- HTTP server creation using native Node.js `http` module
- Middleware: JSON body parsing, URL encoding, request logging

**Development vs Production:**
- Development: Vite middleware integrated for HMR (Hot Module Replacement)
- Production: Static file serving from pre-built dist directory
- Environment-based configuration via NODE_ENV

**API Design:**
- RESTful API endpoints under `/api` prefix
- Routes:
  - `GET /api/movies` - List all movies
  - `GET /api/movies/search?q={query}` - Search movies
  - `GET /api/movies/:id` - Get movie details
  - `GET /api/movies/:id/recommendations` - Get similar movies
  - `GET /api/watchlist` - Get user's watchlist
  - `POST /api/watchlist` - Add movie to watchlist
  - `DELETE /api/watchlist/:movieId` - Remove from watchlist

**Data Layer:**
- In-memory storage implementation (`MemStorage` class) for MVP
- Storage interface defined for easy database migration
- Movie data stored as static TypeScript array with hardcoded entries
- Simple recommendation algorithm based on genre matching

**Validation:**
- Zod schemas for runtime type validation
- Schema shared between client and server via `/shared` directory

### Data Storage Solutions

**Current Implementation:**
- In-memory Map-based storage for watchlist items
- Static movie dataset in TypeScript
- No persistent database (data lost on server restart)

**Database Configuration (Ready for Integration):**
- Drizzle ORM configured for PostgreSQL
- Neon serverless PostgreSQL driver included
- Migration system set up via drizzle-kit
- Schema defined but not yet utilized
- Connection string expected via `DATABASE_URL` environment variable

**Data Models:**
- Movie: id, title, year, genre[], rating, plot, poster, backdrop, runtime, director, cast[], language
- WatchlistItem: id, movieId, addedAt (ISO timestamp)

### Build & Deployment

**Build Process:**
- Client: Vite builds React app to `dist/public`
- Server: esbuild bundles server code to `dist/index.cjs`
- Bundling strategy: Selected dependencies bundled to reduce syscalls on cold starts
- Build script handles both client and server compilation

**Module System:**
- ESM (ECMAScript Modules) throughout codebase
- Path aliases configured: `@/` for client src, `@shared/` for shared types

**Development Workflow:**
- Single dev command runs Express server with Vite middleware
- HMR enabled for fast frontend development
- TypeScript checking via separate `check` script

## External Dependencies

### Third-Party Services & APIs

**External Movie Data:**
- Uses Unsplash for backdrop images
- Uses media-amazon.com for movie poster images
- Static dataset currently; could integrate TMDB/OMDB APIs for dynamic data

**Font Services:**
- Google Fonts CDN for Inter and Montserrat typefaces

### Key NPM Packages

**UI & Styling:**
- Radix UI primitives (@radix-ui/*) for accessible components
- Tailwind CSS for styling
- class-variance-authority (CVA) for component variants
- clsx + tailwind-merge for className management

**Data Fetching & State:**
- @tanstack/react-query for server state
- zod for schema validation
- drizzle-orm + drizzle-zod for database layer

**Database Drivers:**
- @neondatabase/serverless for PostgreSQL connection
- connect-pg-simple for session store (configured but not utilized)

**Development Tools:**
- Vite with React plugin
- esbuild for server bundling
- tsx for TypeScript execution
- @replit/* plugins for Replit integration

**Utilities:**
- wouter for routing
- date-fns for date manipulation
- nanoid for ID generation
- lucide-react for icons

### Environment Variables Required

- `DATABASE_URL` - PostgreSQL connection string (when database is provisioned)
- `NODE_ENV` - Environment mode (development/production)

### Notable Architecture Decisions

**Why In-Memory Storage:**
- Rapid prototyping and MVP development
- Database infrastructure ready but not activated
- Easy migration path via IStorage interface

**Why Drizzle ORM:**
- Type-safe database queries
- Lightweight compared to alternatives
- Good TypeScript integration
- Zod schema generation capability

**Why Vite over Create React App:**
- Faster development server
- Better HMR performance
- Native ESM support
- Smaller bundle sizes

**Why Wouter over React Router:**
- Minimal bundle size (~1.5KB)
- Sufficient for simple routing needs
- Hook-based API similar to React Router