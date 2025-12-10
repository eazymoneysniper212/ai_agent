# vAIce - AI Voice Assistant Landing Page

## Overview

vAIce is a marketing landing page for an AI-powered voice assistant service targeting small and medium businesses. The application showcases a demo voice model trained on hotel/resort data, allowing potential customers to test the service by calling a demo phone number. The site emphasizes the product's ability to reduce missed calls and generate revenue through 24/7 AI-powered customer service.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript using Vite as the build tool and development server.

**Routing**: Uses Wouter for client-side routing, a lightweight alternative to React Router. Currently implements a simple two-route structure (Home page and 404).

**UI Component Library**: Shadcn/ui (New York style variant) built on Radix UI primitives. Components follow a consistent design system with Tailwind CSS for styling.

**State Management**: 
- React Query (@tanstack/react-query) for server state management and data fetching
- React Context API for language switching (Ukrainian/English)
- Local component state for UI interactions

**Styling Approach**:
- Tailwind CSS with custom configuration for consistent spacing, colors, and typography
- CSS custom properties for theming (light mode only currently implemented)
- Design follows "AI SaaS aesthetic" with gradients, animations, and premium visual effects
- Responsive design with mobile-first breakpoints

**Animation Strategy**:
- Intersection Observer API for scroll-triggered animations via custom `useScrollAnimation` hook
- Canvas-based particle system for hero section background
- CSS transitions and transforms for micro-interactions
- Respects `prefers-reduced-motion` for accessibility

**Internationalization**: Custom implementation using React Context, supporting Ukrainian (default) and English languages with all strings stored in the LanguageContext.

**Key Architectural Decisions**:
- **Monorepo Structure**: Client and server code coexist in the same repository with shared types
- **Type Safety**: Full TypeScript coverage across client and server
- **Path Aliases**: Configured for clean imports (@/, @shared/, @assets/)
- **Component Organization**: Organized by feature (sections) rather than type, with reusable UI components in dedicated ui/ directory

### Backend Architecture

**Framework**: Express.js with TypeScript running on Node.js.

**Development vs Production**: Separate entry points for development (index-dev.ts with Vite middleware) and production (index-prod.ts serving static files).

**Server-Side Rendering**: Development mode integrates Vite's middleware for HMR and on-demand compilation. Production serves pre-built static assets.

**Storage Interface**: Abstracted storage layer (IStorage interface) with in-memory implementation (MemStorage). Currently implements user CRUD operations as a template, though the application doesn't actively use authentication.

**API Structure**: Routes are registered via registerRoutes() function in routes.ts. Currently minimal backend logic as the application is primarily a static marketing site.

**Key Architectural Decisions**:
- **Separation of Concerns**: Clear separation between dev and prod server setup
- **Type-Safe API**: Shared schema definitions between client and server via @shared/schema
- **Minimal Backend**: Backend serves primarily as static file server and future API foundation
- **Logging**: Custom logging utility with timestamps for request tracking

### Database & ORM

**ORM**: Drizzle ORM configured for PostgreSQL with Neon serverless driver.

**Schema Definition**: Centralized in shared/schema.ts with Zod validation schemas generated via drizzle-zod.

**Migration Strategy**: Uses drizzle-kit for schema migrations with migrations stored in /migrations directory.

**Current Schema**: Minimal user table (id, username, password) serves as foundation. Application doesn't currently require database for core functionality.

**Key Architectural Decisions**:
- **Shared Types**: Database types are shared between client and server for type safety
- **Schema-First**: Database schema defined in TypeScript, migrations generated from schema
- **Serverless-Ready**: Uses Neon's serverless driver for edge deployment compatibility

### Design System

**Typography**: Inter and Space Grotesk fonts (via Google Fonts) with systematic size scale (5xl-7xl for heroes, 2xl-4xl for subheadings).

**Color System**: HSL-based with CSS custom properties for themability. Primary purple (271° 91% 65%), accent cyan (190° 95% 65%), and chart colors for visualizations.

**Spacing**: Consistent Tailwind spacing units (p-4, p-8, p-12, p-20, p-32) with responsive modifiers.

**Component Variants**: Class Variance Authority (CVA) for type-safe component variants across buttons, badges, cards, etc.

**Key Design Decisions**:
- **Dark Mode Ready**: CSS variables structured for theme switching, though only light mode currently implemented
- **Premium Aesthetic**: Gradient treatments, glass-morphism effects, and particle animations aligned with AI SaaS products
- **Accessibility**: Proper semantic HTML, ARIA labels, and reduced motion support

## External Dependencies

### UI & Component Libraries
- **Radix UI**: Headless component primitives for accessibility and behavior (@radix-ui/react-*)
- **Lucide React**: Icon library for consistent iconography
- **Embla Carousel**: Carousel/slider functionality
- **CMDK**: Command menu component (though not actively used in current implementation)

### Styling & Utilities
- **Tailwind CSS**: Utility-first CSS framework
- **Class Variance Authority**: Type-safe component variants
- **clsx & tailwind-merge**: Conditional class name management

### State & Data Management
- **TanStack Query (React Query)**: Server state management and caching
- **React Hook Form**: Form state management with @hookform/resolvers for validation
- **Zod**: Schema validation and type inference
- **Drizzle Zod**: Bridge between Drizzle ORM and Zod validation

### Database & Backend
- **Neon Serverless (@neondatabase/serverless)**: Serverless PostgreSQL driver
- **Drizzle ORM**: TypeScript ORM for PostgreSQL
- **Express**: Web application framework
- **connect-pg-simple**: PostgreSQL session store (configured but not actively used)

### Development Tools
- **Vite**: Build tool and development server
- **Replit Plugins**: Runtime error overlay, cartographer, and dev banner for Replit environment
- **esbuild**: Server-side bundling for production
- **tsx**: TypeScript execution for development

### Routing
- **Wouter**: Lightweight client-side routing alternative to React Router

### Date Utilities
- **date-fns**: Modern date utility library for formatting and manipulation

### Key Dependency Decisions
- **Serverless-First**: Chosen Neon and Drizzle for serverless PostgreSQL compatibility
- **Minimal Bundle**: Wouter over React Router for smaller bundle size
- **Type Safety**: Zod and Drizzle Zod ensure end-to-end type safety from database to UI
- **Replit Optimized**: Integrated Replit-specific tooling for better development experience
- **Component Composition**: Radix UI provides accessible primitives, Shadcn/ui provides styled implementations