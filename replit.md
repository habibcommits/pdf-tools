# PDF Tools Suite

## Overview

A comprehensive web-based PDF toolkit providing 50+ tools for PDF manipulation, conversion, and editing. Built as a client-side application for maximum privacy and performance, this suite offers tools for merging, splitting, compressing, converting, and editing PDF files without requiring server uploads. The application features a Material Design 3 interface with utility-first styling, ensuring clarity and efficiency for productivity-focused workflows.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework Stack:**
- React 18+ with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR and optimized production builds
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and caching

**UI Component System:**
- shadcn/ui component library (New York style) built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Material Design 3 principles adapted for productivity tools
- Custom spacing scale (2, 4, 6, 8, 12, 16 units) for consistent layout
- Responsive grid system: 1 column (mobile) → 2 (tablet) → 3 (desktop) → 4 (wide screens)

**State Management:**
- LocalStorage for user preferences (favorites, recently used tools, theme)
- React Context for theme state (light/dark mode)
- Component-level state with React hooks for file processing workflows
- No global state management library - keeping state localized to features

**Client-Side PDF Processing:**
- pdf-lib for PDF manipulation (merge, split, watermark, protect)
- Direct browser-based processing - files never leave the client
- File handling through browser File API and drag-and-drop interfaces
- Preview generation using base64 encoding or blob URLs

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript for type safety
- Minimalist API surface - most processing happens client-side
- Vite middleware integration for development hot-reloading
- Static file serving for production builds

**Development Architecture:**
- Separate client and server directories with shared schema definitions
- Path aliases: `@/` for client, `@shared/` for shared types
- ESM module system throughout
- TypeScript configuration with strict mode enabled

**Storage Interface:**
- In-memory storage implementation (MemStorage) for development
- Interface-based design allowing easy swap to database implementation
- User model defined but currently unused (prepared for future auth features)

### Data Storage Solutions

**Database Schema (Drizzle ORM):**
- PostgreSQL dialect configured via Neon serverless driver
- Schema-first approach with TypeScript types generated from database schema
- Drizzle Kit for migrations management (schema in `shared/schema.ts`)
- Currently minimal - User table defined but not actively used
- Database provisioned but application operates client-side by design

**Client-Side Storage:**
- LocalStorage for persistent user preferences:
  - Favorite tools array (tool IDs)
  - Recently used tools array (tool IDs)
  - Theme preference (light/dark)
- No sensitive data stored locally
- Session-based file handling in memory only

**Tool Data Structure:**
- Static tool definitions in `client/src/lib/tools-data.ts`
- Categories: favorites, recent, all, convert-to-pdf, convert-from-pdf, edit-pdf, organize-pdf, optimize-pdf, convert-images
- Each tool defines: id, name, description, icon (Lucide React), categories, and path

### Authentication & Authorization

**Current State:**
- No authentication implemented
- Application operates as fully public tool suite
- User schema exists in database for future implementation

**Prepared Infrastructure:**
- User model with username field
- Storage interface includes user CRUD methods
- Session middleware ready (connect-pg-simple configured)

### External Dependencies

**PDF Processing Libraries:**
- pdf-lib: Core PDF manipulation (create, modify, merge, split)
- file-saver: Client-side file downloads after processing

**UI Component Libraries:**
- Radix UI: Accessible, unstyled component primitives (dialogs, dropdowns, tooltips, etc.)
- Lucide React: Icon system (200+ icons)
- cmdk: Command palette interface
- react-dropzone: Drag-and-drop file upload zones
- embla-carousel-react: Touch-friendly carousels

**Form & Validation:**
- React Hook Form: Form state management
- Zod: Schema validation and type inference
- @hookform/resolvers: Integration between React Hook Form and Zod

**Styling & Design:**
- Tailwind CSS: Utility-first CSS framework
- class-variance-authority: Type-safe variant handling
- tailwind-merge & clsx: Conditional class name composition
- Google Fonts (Inter): Primary typeface loaded via CDN

**Development Tools:**
- @replit/vite-plugin-runtime-error-modal: Enhanced error display in development
- @replit/vite-plugin-cartographer: Code navigation assistance
- tsx: TypeScript execution for development server
- esbuild: Production bundling for server code

**Database & ORM:**
- Drizzle ORM: Type-safe SQL query builder
- @neondatabase/serverless: Neon PostgreSQL serverless driver
- drizzle-zod: Generate Zod schemas from Drizzle tables
- connect-pg-simple: PostgreSQL session store (configured but not actively used)

**Date & Time:**
- date-fns: Lightweight date manipulation and formatting

**Build Configuration:**
- Vite with React plugin
- PostCSS with Tailwind and Autoprefixer
- TypeScript with strict mode and ESNext modules
- Path alias resolution for clean imports