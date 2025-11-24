# BookEase - Appointment Booking Platform

## Overview

BookEase is a modern appointment booking web application inspired by Calendly's user experience patterns. It provides a conversion-optimized booking flow with real-time availability, automated reminders, and a professional, trustworthy interface. The platform is designed for service-based businesses (healthcare, salons, consultations) to manage appointments efficiently with minimal administrative overhead.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- **React 18** with TypeScript for type-safe component development
- **Vite** as the build tool and development server with HMR (Hot Module Replacement)
- **Wouter** for lightweight client-side routing (chosen over React Router for smaller bundle size)
- **TanStack Query v5** for server state management, caching, and optimistic updates

**UI Component Strategy**
- **shadcn/ui** component library built on Radix UI primitives for accessible, customizable components
- **Tailwind CSS** for utility-first styling with a custom design system
- **New York** style variant from shadcn with custom color scheme and spacing primitives
- Component composition pattern: isolated, reusable components in `/client/src/components`

**Design System**
- Typography: DM Sans (primary), Inter fallback, system UI for forms
- Spacing: Tailwind units (3, 4, 6, 8, 12, 16, 20, 24)
- Container strategy: Responsive max-widths (max-w-7xl for hero, max-w-6xl for booking, max-w-4xl for forms)
- Color system: HSL-based CSS custom properties supporting light/dark modes
- Elevation system: Layered shadows with hover/active states

**State Management Approach**
- Server state: TanStack Query with infinite stale time (manual invalidation on mutations)
- Form state: React Hook Form with Zod validation integration
- Local UI state: React useState/useContext for ephemeral data (date/time selection)
- No global state library needed due to simple data flow

### Backend Architecture

**Server Framework**
- **Express.js** with TypeScript running in ESM mode
- Dual-mode setup: Development (tsx with Vite middleware) and Production (esbuild bundled)
- Custom logging middleware for API request tracking

**API Design**
- RESTful endpoints following resource-based URL patterns
- JSON request/response format with Zod schema validation
- Error handling: HTTP status codes with descriptive JSON error messages
- CRUD operations for appointments: GET (all/single), POST (create), DELETE

**Data Layer**
- **Drizzle ORM** for type-safe database queries and schema definition
- PostgreSQL dialect configured (via `@neondatabase/serverless` driver)
- Schema-first approach: single source of truth in `/shared/schema.ts`
- Zod schema generation from Drizzle schemas using `drizzle-zod`

**In-Memory Fallback**
- `MemStorage` class implements `IStorage` interface for development without database
- Uses Map data structures with UUID generation via Node crypto module
- Seamless swap between in-memory and database storage via dependency injection

### Data Storage

**Database Schema**
- **Users table**: id (UUID primary key), username (unique), password (hashed)
- **Appointments table**: id (UUID), fullName, email, phone, serviceType, appointmentDate (timestamp), notes (optional), createdAt (auto-generated)
- Schema versioning: Drizzle migrations in `/migrations` directory

**Database Connection**
- Neon serverless PostgreSQL driver for edge/serverless compatibility
- Connection pooling handled by Neon driver
- Environment-based configuration via `DATABASE_URL`

**Data Validation**
- Input validation: Zod schemas derived from Drizzle table definitions
- Type inference: TypeScript types generated from schema (`$inferSelect`, `$inferInsert`)
- Shared validation between client and server via `/shared/schema.ts`

### Authentication & Authorization

**Current State**
- User schema defined but authentication not yet implemented
- Placeholder Sign In button in header
- Future implementation likely session-based (connect-pg-simple dependency present for PostgreSQL session store)

### External Dependencies

**Core Services**
- **Neon Database**: Serverless PostgreSQL hosting (inferred from `@neondatabase/serverless` dependency)
- **Google Fonts**: DM Sans, Inter, Fira Code, Geist Mono, Architects Daughter font families

**Development Tools**
- **Replit Platform**: Development environment integrations (vite plugins for cartographer, dev banner, runtime error overlay)
- **Drizzle Kit**: Database migration management and schema pushing

**UI Libraries**
- **Radix UI**: 20+ headless component primitives (dialog, dropdown, select, calendar, etc.)
- **Lucide React**: Icon library for consistent iconography
- **date-fns**: Date manipulation and formatting
- **embla-carousel-react**: Touch-enabled carousel component
- **cmdk**: Command menu component (keyboard-driven UI)
- **react-day-picker**: Calendar component for date selection

**Build & Development**
- **esbuild**: Production server bundling (fast compilation)
- **tsx**: TypeScript execution for development server
- **PostCSS**: CSS processing with Tailwind and Autoprefixer
- **Vite plugins**: Runtime error modal, development banner, code cartographer

**Styling & Utilities**
- **class-variance-authority**: Type-safe component variant management
- **clsx & tailwind-merge**: Conditional className composition
- **Tailwind CSS**: Utility-first CSS framework with custom configuration