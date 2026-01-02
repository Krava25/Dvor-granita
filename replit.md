# Granite Monuments E-commerce Site

## Overview
This project is a full-stack e-commerce platform for selling Russian granite monuments online. It features a modern React frontend, an Express.js backend, and a PostgreSQL database. The site offers products in categories like vertical monuments, horizontal monuments, complexes, and paving stones. Key capabilities include comprehensive user management with an admin panel, secure authentication, hierarchical product categorization, and integrated communication systems for customer interaction. The business vision is to establish a robust and culturally relevant online presence for granite monument sales, leveraging a user-friendly and feature-rich platform to capture market potential.

## User Preferences
Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend
- **Framework**: React with TypeScript (Vite)
- **Routing**: Wouter
- **State Management**: TanStack Query
- **UI Components**: Shadcn/ui (built on Radix UI)
- **Styling**: Tailwind CSS with a custom Russian e-commerce design system (light/dark mode, Open Sans typography, responsive grid).

### Backend
- **Server**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM for PostgreSQL
- **Schema**: Shared TypeScript schema with Zod validation
- **API**: RESTful API (`/api` prefix) with full CRUD operations
- **Authentication**: Dual-mode session-based authentication for Admin (username/password with bcrypt hashing, role-based access control) and Customer (phone-based, restricted to existing orders).
- **Authorization**: Granular tab-level permission system with four roles (admin, user, moderator, manager) and customer-specific access, enforced on both frontend and backend. Admin role bypasses all permission checks.
- **Admin Routes**: Protected endpoints for managing users, products, categories, and site content.

### Data Storage
- **Primary Database**: PostgreSQL (Neon serverless)
- **ORM**: Drizzle ORM with migrations
- **Schema**: Tables for users, customer_accounts, products, contact requests, quick orders, chat sessions, and chat messages.

### Key Features
- **User Management**: CRUD for users, role-based access, password hashing, and secure avatar upload.
- **Product Management**: Admin panel for product management, including secure image upload.
- **Warehouse & Finance Integration**: Comprehensive warehouse management with stock tracking, supplier management, purchase orders, payment management, and financial analytics. Includes a dedicated write-offs system with dual-panel item selection. Desktop (xl+) warehouse view features resizable tree/table panels using ResizablePanelGroup.
- **Installation and Transport Management**: Admin panel tab for tracking services with cost summaries.
- **Communication Systems**: Contact form with Telegram notifications, quick orders with rich Telegram notifications, Jivosite-style live chat with Telegram bot integration and WebSocket real-time communication.
- **Dual Authentication System**: Separate secure flows for admins and customers.
- **Printable Order Documents**: Generates formal order documents from the admin panel.
- **Order Editing Functionality**: Comprehensive admin panel feature for editing existing quick orders.
- **Telegram Bot Order Search with Phone Verification**: Secure two-step system for customers to retrieve order information.
- **Conditional Variant Validation**: Smart validation requiring variant selection only for products with defined variants.
- **Order Viewing Status Tracking**: Visual indicator for unviewed orders in the admin panel.
- **Comprehensive Audit Logging System**: Complete audit trail for all order operations (purchase and customer orders) with employee attribution, detailed change tracking, and full record reconstruction.
- **Trash/Recycle Bin System**: Soft delete system for quickOrders and purchaseOrders with recovery capabilities via a dedicated TrashManager component.
- **Hybrid Paving Slab Order System**: Supports traditional monuments and paving slabs with dedicated order types, warehouse extensions, and admin panel enhancements.
- **Variant-Warehouse Integration**: Product variants composed of warehouse items with configurable quantities and prices, managed via dedicated API and enhanced admin UI.
- **Email Portrait Ingestion System**: Automated system for ingesting retouched portraits from IMAP email accounts, featuring:
    - Duplicate email and file detection.
    - Automatic matching of portraits to orders via order number or customer surname.
    - Smart portrait type assignment (primary/additional).
    - Admin panel "Ретушь" section for management and IMAP configuration.
    - Secure file storage with automatic thumbnail generation, including PSD thumbnail extraction using @webtoon/psd.
    - Advanced UI for portrait gallery and reattachment.
- **Watermark System**: Complete watermark application system for protecting product and gallery images, featuring:
    - Admin panel settings for uploading transparent PNG watermarks.
    - Global and category-specific settings with toggles and six positioning modes.
    - Server-side watermark application using Sharp library.
    - Secure serving of watermarked images.
- **Dynamic Menu Management System**: Admin-configurable navigation menu with hybrid approach:
    - Database-driven menu items stored in menu_items table.
    - Two item types: category links (with dropdown subcategories) and custom URLs (external/internal).
    - Admin panel "Меню" tab for CRUD operations, reordering, and visibility toggle.
    - CategoryNav component with smart fallback to category groups if no menu items configured.
    - Support for opening custom links in new tab.
- **Warehouse-Category Linking System**: Dynamic linking of site categories to warehouse groups for automatic product display:
    - Categories can be linked to warehouse groups via warehouseGroupId field.
    - When linked, products from the warehouse group are automatically displayed in that category.
    - Admin UI in category editor for selecting warehouse group.
    - Public API endpoint /api/warehouse-items/by-group/:groupId for fetching items.
    - Catalog dynamically detects warehouse-linked categories and displays appropriate items.
- **Automatic Portrait Cleanup**: Portraits are automatically deleted when order status changes to paid/completed:
    - Deletes portrait files from uploads/portraits/ and thumbnails.
    - Removes portrait records from database.
    - Triggered by status change endpoint and mark-paid endpoint.
- **Comprehensive Storage Cleanup System**: Automatic and manual cleanup of orphaned files across all uploads/:
    - **Automatic Weekly Cleanup**: Runs on server startup and every 7 days automatically.
    - **All Folders Scanned**: portraits/, products/, gallery/, slides/, avatars/, warehouse/, categories/, homepage/, watermarks/, pages/ (including videos/).
    - GET /api/admin/storage/scan - Comprehensive scan of all upload directories for orphaned files.
    - POST /api/admin/storage/cleanup - Manual deletion of orphaned files with path traversal protection.
    - Compares files on disk with database records from all relevant tables.
    - Reports total size of orphaned files and cleanup results logged to console.
- **SEO Redirect Management System**: Complete 301/302 redirect system for preserving search engine rankings during site migration:
    - Database table 'redirects' with fromPath, toPath, isPermanent, isActive, hitCount, createdAt.
    - Express middleware for automatic redirect handling with path normalization (handles URLs with/without trailing slashes).
    - Admin panel tab in Settings -> Site -> Redirects for CRUD operations.
    - Hit count tracking for monitoring redirect usage.
    - Support for both permanent (301) and temporary (302) redirects.
    - Skips API routes and static assets for performance.

## External Dependencies
- **@neondatabase/serverless**: PostgreSQL database connection.
- **drizzle-orm**: ORM and query builder.
- **@tanstack/react-query**: Server state management.
- **wouter**: Client-side routing.
- **@radix-ui/***: Headless UI primitives.
- **Vite**: Frontend build tool.
- **TypeScript**: Language.
- **Tailwind CSS**: CSS framework.
- **ESBuild**: Backend bundling.
- **Shadcn/ui**: Component library.
- **Lucide React**: Icon library.
- **Drizzle Kit**: Database migrations.
- **Zod**: Runtime type validation.
- **Multer**: For handling file uploads.
- **Connect PG Simple**: PostgreSQL session storage.
- **Telegram Bot API**: For instant notifications and chat integration.
- **ws**: WebSocket library for real-time bidirectional chat communication.
- **@webtoon/psd**: PSD file parsing and composite image extraction.
- **Sharp**: High-performance image processing for thumbnail generation and watermark application.