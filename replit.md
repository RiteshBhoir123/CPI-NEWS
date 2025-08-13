# SAP CPI News Hub

## Overview

This is a full-stack web application that aggregates and displays SAP Cloud Platform Integration (CPI) news articles. The application provides a modern, responsive interface for browsing news articles with features like categorization, search functionality, bookmarking, and detailed article views. It follows a monorepo structure with shared TypeScript schemas and separate client/server directories.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React + TypeScript**: Modern React application with TypeScript for type safety
- **Vite**: Build tool and development server for fast hot module replacement
- **Tailwind CSS**: Utility-first CSS framework for styling
- **shadcn/ui**: Component library built on Radix UI primitives for consistent UI components
- **TanStack Query**: Data fetching and caching library for managing server state
- **Wouter**: Lightweight client-side routing library

### Backend Architecture
- **Express.js**: Node.js web framework for handling HTTP requests
- **TypeScript**: Type-safe server-side development
- **In-Memory Storage**: Simple memory-based storage implementation for articles (MemStorage class)
- **News API Integration**: Supports multiple news APIs (NewsAPI and GNews) for fetching articles
- **RESTful API**: Clean REST endpoints for news operations

### Data Layer
- **Drizzle ORM**: Type-safe database ORM configured for PostgreSQL
- **Zod Schemas**: Runtime type validation for data models
- **Shared Schema**: Common TypeScript interfaces between client and server
- **Local Storage**: Browser storage for bookmarking functionality

### Development Features
- **Hot Module Replacement**: Vite development server with fast refresh
- **TypeScript Path Mapping**: Organized imports with @ aliases
- **ESM Modules**: Modern JavaScript module system throughout
- **Shared Types**: Common schema definitions prevent type mismatches

### Component Architecture
- **Atomic Design**: Small, reusable UI components built with shadcn/ui
- **Custom Components**: Application-specific components (NewsCard, FilterBar, etc.)
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Accessibility**: Built-in accessibility features from Radix UI primitives

### State Management
- **Server State**: TanStack Query for API data caching and synchronization
- **Local State**: React hooks for component-level state
- **Browser Storage**: Local storage for persistent user preferences and bookmarks

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: Neon database driver for PostgreSQL connections
- **drizzle-orm**: Database ORM for type-safe queries
- **express**: Web framework for the backend server
- **vite**: Build tool and development server

### UI and Styling
- **@radix-ui/***: Headless UI component primitives for accessibility
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library

### Data and API
- **@tanstack/react-query**: Server state management and caching
- **zod**: Runtime type validation
- **date-fns**: Date manipulation utilities

### Development Tools
- **tsx**: TypeScript execution for development
- **esbuild**: JavaScript bundler for production builds
- **@replit/vite-plugin-runtime-error-modal**: Development error handling
- **@replit/vite-plugin-cartographer**: Development tooling for Replit

### External APIs
- **NewsAPI**: Primary news source (requires NEWS_API_KEY or NEWSAPI_KEY)
- **GNews API**: Alternative news source (requires GNEWS_API_KEY or GNEWS_KEY)
- **PostgreSQL Database**: Production database via DATABASE_URL environment variable

The application is designed to be deployed on Replit with proper environment variable configuration for database connectivity and news API access.