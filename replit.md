# replit.md

## Overview

This is a restaurant order management system built as a web application with a Kanban-style interface. The system allows restaurant staff to manage orders through three columns: "Pedidos" (new orders), "Em Preparação" (orders being prepared), and "Envios" (orders for delivery). Orders can be moved between columns via drag-and-drop functionality, and the system integrates with external webhooks for real-time order updates.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Components**: shadcn/ui component library built on top of Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming (light/dark mode support)
- **State Management**: TanStack Query (React Query) for server state management
- **Drag & Drop**: react-beautiful-dnd for Kanban board interactions
- **Routing**: wouter for lightweight client-side routing

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with endpoints for order management
- **Development**: Hot module replacement via Vite integration in development mode
- **Error Handling**: Centralized error handling middleware

### Data Storage
- **Database**: PostgreSQL with Neon Database serverless driver
- **ORM**: Drizzle ORM for type-safe database interactions
- **Schema**: Single orders table with fields for customer info, order details, status, and timestamps
- **Migrations**: Drizzle Kit for schema management and migrations
- **Fallback**: In-memory storage implementation for development/testing

### Authentication & Authorization
- No authentication system implemented - appears to be designed for internal restaurant staff use

### Key Features
- **Kanban Interface**: Three-column layout for order status management
- **Order Management**: CRUD operations for restaurant orders
- **Webhook Integration**: External webhook system for order synchronization
- **Theme Support**: Light/dark mode toggle with persistent preferences
- **Responsive Design**: Mobile-first approach with responsive breakpoints
- **Real-time Updates**: Manual refresh functionality with webhook triggers

## External Dependencies

### Third-Party Services
- **Neon Database**: Serverless PostgreSQL database hosting
- **External Webhook**: Order management webhook at `https://aula-n8n.riftvt.easypanel.host/webhook/8e3a5307-c16b-44ce-aa4c-0ce75cb7601f`

### Key Libraries
- **UI Framework**: React 18 with TypeScript
- **Database**: Drizzle ORM with Neon serverless driver
- **HTTP Client**: Native fetch API with TanStack Query wrapper
- **Validation**: Zod for runtime type validation and schema parsing
- **Styling**: Tailwind CSS with class-variance-authority for component variants
- **Icons**: Lucide React for consistent iconography
- **Development**: Vite with hot reload and TypeScript compilation

### Development Tools
- **Build System**: Vite for fast development and optimized production builds
- **TypeScript**: Full type safety across frontend, backend, and shared schemas
- **ESBuild**: Server-side bundling for production deployment
- **PostCSS**: CSS processing with Tailwind integration