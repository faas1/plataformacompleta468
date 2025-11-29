# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## Recent Changes (November 29, 2025)
- ✅ Improved PrintLabelDialog with automatic barcode preview generation
  - Preview now appears automatically when dialog opens and when printer config loads
  - Uses API endpoint `/api/label-designer/generate-barcode-base64` for real barcode images
- ✅ Implemented auto-detection system for printer/label settings
  - Detects optimal DPI based on label size (300 for small, 203 for standard)
  - Persists changes automatically via updateConfig API when label size changes
  - Shows success/error toast notifications for auto-adjustments
- ✅ Enhanced PrinterConfig UI with clearer UX
  - Auto-suggestions panel shows optimal settings
  - "Apply All Optimizations" updates form values with clear messaging about needing manual save
  - Added live label preview and summary panel
- ✅ Smart label content scaling based on label dimensions
  - Automatically adjusts font sizes and barcode heights for small labels
  - Hides optional fields on small labels to prevent overflow

## Previous Changes (November 28, 2025)
- ✅ Successfully imported fresh GitHub clone to Replit environment
- ✅ Installed all npm dependencies (989 packages)
- ✅ DATABASE_URL already configured from previous setup
- ✅ Generated and configured new JWT_SECRET for secure authentication
- ✅ Ran database migrations successfully (npm run db:push)
- ✅ Verified Vite configuration already supports Replit proxy (allowedHosts: ['all'], host: 0.0.0.0, port: 5000)
- ✅ Configured workflow "Start application" running on port 5000
- ✅ Configured VM deployment with build and run commands  
- ✅ Application is running successfully in development mode
- ✅ Frontend loading with login screen (Nexus Intelligence)
- ✅ All background services initialized (queues, monitoring, automation)
- ✅ Fixed TemplateManager.tsx JSX indentation issue (Dialog closing tag) and re-enabled component
- ✅ Added 12 default jewelry label templates for label designer:
  - 5 Etiquetas Adesivas (rolo): 65x10mm, 95x12mm, 100x15mm, 67x12mm, 36x14mm
  - 4 Tags Brincos: 48x88mm, 42.5x48mm, 40x48mm, 48x80mm
  - 3 Tags Colares/Bijuteria: 88x98mm, 55x90mm, 47x60mm
- ✅ Label designer fully functional with templates, barcodes, QR codes, and PDF/ZPL export

## Current Status
- ✅ Application running on port 5000 (http://localhost:5000)
- ✅ Database migrations completed (7 WhatsApp labels + 12 label templates seeded)
- ✅ JWT_SECRET configured for authentication (shared environment)
- ✅ SESSION_SECRET configured by Replit
- ✅ Background job queues initialized (emails, analytics, notifications, data-processing)
- ✅ Frontend and backend both operational
- ✅ Vite HMR connected and working
- ✅ PWA support detected and ready
- ✅ Deployment configured for VM (build: npm run build, run: npm start)
- ✅ Label designer system fully functional with TemplateManager component
- ⚠️ Supabase not configured (optional - system works without it)
- ⚠️ Redis not configured (optional - using in-memory cache as fallback)
- ⚠️ Default login credentials: admin@example.com (password will be generated on first use)

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, ZPL conversion, and direct thermal printing via QZ Tray or universal browser printing.

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
- **Form System:** Multi-page wizard for public forms with page-level validation, progress tracking, and customizable pages.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache. Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
- **Printing Systems:**
    - **QZ Tray Integration:** Direct connection to local thermal printers (Zebra, Elgin, etc.) with automatic printer detection, multi-printer support, and ZPL/EPL/ESC-POS generation.
    - **Universal Browser Printing:** 100% browser-based printing for any printer (thermal, inkjet, laser) via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes, triggering the browser's print dialog.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
- **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **QZ Tray:** Optional local application for direct thermal printer communication.