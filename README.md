# Sourav Mitra — Artist Portfolio & Custom CMS

![Next.js](https://img.shields.io/badge/Next.js-16.5.3-black?style=flat&logo=next.js)
![React](https://img.shields.io/badge/React-19.3.1-61DAFB?style=flat&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat&logo=tailwindcss)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0.45.4-C5F74F?style=flat&logo=drizzle)
![Neon PostgreSQL](https://img.shields.io/badge/Neon-PostgreSQL-00E599?style=flat&logo=postgresql)
![CodeQL](https://img.shields.io/badge/CodeQL-Passing-brightgreen?style=flat&logo=github)

A high-performance artist portfolio, digital gallery, and in-house content management system (CMS) tailored specifically for illustrator and fine artist **Sourav Mitra**. Built with Next.js (App Router), React 19, TypeScript, Tailwind CSS v4, and Neon Serverless PostgreSQL managed via Drizzle ORM.

---

## 🌟 Key Highlights & Features

### 🎨 1. Bespoke Visual Portfolio
- **Curated Galleries**: Specialized showcases for **Book Covers**, **Illustration**, and **Fine Art**.
- **Dynamic Hero View**: Full-viewport artwork framing with parallax depth, responsive portrait/landscape alignment, and customizable call-to-actions.
- **Featured Projects Carousel**: Interactive multi-card carousels with smooth touch/drag physics across mobile and desktop.
- **Case-Study Project Pages**: Vertical showcase layout for individual projects featuring high-resolution artwork, metadata (medium, publisher, dimensions, year), custom modules, and interactive controls.
- **Visitor Interactions**: Atomic like/unlike toggling, cooldown-protected view counters, artwork sharing (with icon-based social links), and comment sections backed by signed visitor cookies.

### 🛠️ 2. In-House Headless CMS & Visual Builders
- **GrapesJS Visual Page Builder**: Drag-and-drop canvas editor for crafting custom page layouts, typography, and styling.
- **Dual Project Editing Workflow**: Structured project metadata editing (`ProjectsAdmin`) paired with a visual case-study module builder (`BehanceProjectBuilder`).
- **Dynamic Block Portals**: React component injectors (`CmsDynamicBlockPortal`) that embed live features (carousels, testimonials, client tickers, contact forms, counters) inside CMS-authored blocks.
- **Preview & Page Lifecycle**: Preview route (`/admin/preview/[id]`) with lifecycle banner controls (`DraftPreviewBanner`), publish/unpublish actions, and soft-delete trash restoration.
- **Navigation, Theme & Custom Fonts**: Dynamic header/footer/theme management backed by atomic `db.batch` updates, Google Fonts support, and custom font uploads (`CustomFontModal` / `/api/cms/fonts`).
- **Media Library**: Vercel Blob-backed asset manager for uploading, previewing, listing, and deleting high-resolution artwork and fonts.
- **Inquiries Inbox**: Contact form dashboard (`MessagesAdmin`) with read/unread tracking, project categorization, and direct email replies.

### 🛡️ 3. Security & Engineering Rigor
- **Hardened Against Common Web Vulnerabilities**: Protected against DOM XSS (`js/xss-through-dom`), polynomial ReDoS (`js/polynomial-redos`), and log injection (`js/log-injection`) using strict allow-list sanitization (`isomorphic-dompurify`), linear-time string helpers, and CodeQL scanning.
- **Signed Sessions & Auth**: Admin authentication using HMAC-SHA256 session tokens (`jose`), salted PBKDF2 password hashing, session versioning for revocation, shared route auth guards (`lib/require-session.ts`), and optional Google OAuth 2.0 login.
- **Atomic Concurrency Controls**: SQL atomic increments, cooldown windows, and `db.batch` updates keep interactions and settings consistent under concurrent requests (compatible with Neon's stateless HTTP driver).
- **Spam & Abuse Protection**: Rate limiting and honeypot filtering on contact submissions.
- **Vulnerability Reporting**: See [SECURITY.md](SECURITY.md) for reporting guidelines.

---

## 🏗️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Framework** | [Next.js 16 (App Router)](https://nextjs.org/) | Server Components, dynamic rendering, and API route handlers |
| **Language** | [TypeScript 5](https://www.typescriptlang.org/) | End-to-end static type safety |
| **UI Library** | [React 19](https://react.dev/) | Client & Server Components, Portals, and concurrent rendering |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | Utility-first styling with Obsidian & Gold design tokens |
| **Database** | [Neon Serverless PostgreSQL](https://neon.tech/) | Serverless Postgres with pooled and direct connection URLs |
| **ORM** | [Drizzle ORM](https://orm.drizzle.team/) | Type-safe SQL schema definitions, relations, and migrations |
| **Visual Builder** | [GrapesJS](https://grapesjs.com/) | Visual canvas editor for CMS pages |
| **Media Storage** | [Vercel Blob](https://vercel.com/docs/storage/vercel-blob) (`v3`) | Object storage for artwork and custom fonts |
| **Sanitization** | [DOMPurify (isomorphic)](https://github.com/kkomelin/isomorphic-dompurify) | Allow-list HTML and CSS sanitization |
| **Email Delivery** | [Resend](https://resend.com/) | Transactional inquiry and account recovery emails |
| **Validation** | [Zod 4](https://zod.dev/) | Runtime request and schema validation |

---

## 📂 Project Structure

```text
souravmitra/
├── app/                            # Next.js App Router (pages & API routes)
│   ├── about/                      # About page
│   ├── admin/                      # CMS dashboard & preview routes
│   │   └── preview/[id]/           # Page preview viewer with lifecycle banner
│   ├── api/                        # Backend REST API route handlers
│   │   ├── auth/                   # Login, logout, password recovery & Google OAuth
│   │   ├── cms/                    # Pages CRUD, custom fonts & site settings
│   │   ├── contact/                # Rate-limited contact inquiry submission
│   │   ├── inquiries/              # Admin inquiry inbox management
│   │   ├── media/                  # Vercel Blob upload, list & delete
│   │   └── projects/               # Projects CRUD + [id]/(likes|views|comments)
│   ├── book-covers/                # Book Covers gallery & project detail pages
│   ├── contact/                    # Contact page
│   ├── fine-art/                   # Fine Art gallery & project detail pages
│   ├── illustration/               # Illustration gallery & project detail pages
│   ├── p/[slug]/                   # Dynamic CMS pages
│   ├── globals.css                 # Tailwind v4 theme tokens & base styles
│   ├── layout.tsx                  # Root layout, metadata, favicons & fonts
│   └── page.tsx                    # Home page
├── components/                     # Reusable React components
│   ├── cms/                        # GrapesEditor, BehanceProjectBuilder, ProjectsAdmin,
│   │                               # MediaLibrary, NavigationAdmin, MessagesAdmin,
│   │                               # CustomFontModal, DraftPreviewBanner, etc.
│   ├── Header.tsx                  # Global responsive header with dynamic navigation
│   └── Footer.tsx                  # Global site footer with social links
├── db/                             # Database layer
│   ├── index.ts                    # Neon HTTP client initialization
│   ├── schema.ts                   # Drizzle ORM schema definitions
│   └── migrations/                 # Drizzle SQL migrations & snapshots
├── lib/                            # Shared helpers & server utilities
│   ├── auth.ts                     # PBKDF2 hashing & signed session tokens
│   ├── behance-modules.ts          # Project case-study module helpers
│   ├── dynamic-blocks.ts           # Dynamic block parsing & extraction
│   ├── google-auth.ts              # Google OAuth helpers
│   ├── navigation.ts               # Navigation schemas, sanitization & normalizers
│   ├── projects.ts                 # Project slug & serialization helpers
│   ├── rate-limit.ts               # Request rate limiting
│   ├── require-session.ts          # Shared admin session guard
│   ├── sanitize.ts                 # DOMPurify HTML/CSS & log/slug sanitizers
│   ├── schemas.ts                  # Shared Zod validation schemas
│   └── visitor-session.ts          # Signed anonymous visitor cookies
├── scripts/                        # Admin, seeding & verification scripts
│   ├── blob-list.ts                # Lists objects in Vercel Blob storage
│   ├── create-admin.ts             # Creates an admin account in Postgres
│   ├── seed-all-pages.ts           # Seeds default CMS pages
│   ├── seed-projects.ts            # Seeds initial portfolio projects
│   ├── test-interactions-e2e.ts    # HTTP route & concurrency integration suite
│   └── test-sanitization.ts        # XSS, CSS, log-injection & ReDoS security tests
├── .github/workflows/              # CI, CodeQL, integration & gated prod migration
├── public/                         # Static assets (icons, fallback images, fonts)
├── LICENSE                         # MIT License (source code)
└── SECURITY.md                     # Security policy & reporting instructions
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js**: `>=22.23.2`
- **Package Manager**: `npm`
- **Neon Database**: A dedicated **dev/test branch** for local development (avoid pointing local `.env` at production)

### 1. Clone & Install

```bash
git clone https://github.com/Tanmoy-141/souravmitra.git
cd souravmitra
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```env
# Database connection (use a Neon dev branch for local development)
DATABASE_URL=postgresql://user:password@ep-sample.region.neon.tech/neondb?sslmode=require

# Session signing secret (generate with: openssl rand -base64 48)
AUTH_SECRET=your-32-plus-char-cryptographic-secret

# Initial admin bootstrap account (used on first login if users table is empty)
ADMIN_USERNAME=your-admin-username
ADMIN_PASSWORD=your-secure-password
ADMIN_EMAIL=admin@example.com

# Media storage (Vercel Blob)
BLOB_READ_WRITE_TOKEN=vercel_blob_rw_...

# Optional: Email delivery (Resend — falls back to console logging when unset)
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL="Sourav Mitra Portfolio <notifications@yourdomain.com>"
OWNER_EMAIL=admin@example.com

# Optional: Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback
```

### 3. Initialize the Database

```bash
# Run checked-in SQL migrations (use Neon's direct/non-pooled URL for DDL)
npm run db:migrate

# Or push schema directly during local prototyping
npm run db:push

# Optional: generate a new migration after editing db/schema.ts
npm run db:generate

# Optional: inspect database tables locally
npm run db:studio

# Seed default pages and initial portfolio projects
npm run db:seed-pages
npm run db:seed-projects
```

To create an admin user manually via CLI:

```bash
npx tsx scripts/create-admin.ts
```

### 4. Run the Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) for the portfolio and [http://localhost:3000/admin](http://localhost:3000/admin) for the CMS dashboard.

---

## 📜 Available npm Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Start the production server |
| `npm run typecheck` | Run `next typegen && tsc --noEmit` |
| `npm run lint` | Run ESLint across the repository |
| `npm run db:generate` | Generate Drizzle SQL migrations from `db/schema.ts` |
| `npm run db:migrate` | Apply pending migrations from `db/migrations` |
| `npm run db:push` | Push schema directly (dev only) |
| `npm run db:studio` | Launch Drizzle Studio |
| `npm run db:seed-pages` | Seed default CMS pages |
| `npm run db:seed-projects` | Seed initial portfolio projects |
| `npm run blob:list` | List assets stored in Vercel Blob |

---

## 🧪 Testing & Quality Assurance

Run the local checks before opening a PR:

```bash
# 1. Type generation & TypeScript check
npm run typecheck

# 2. ESLint
npm run lint

# 3. Security sanitization & ReDoS regression tests
npx tsx scripts/test-sanitization.ts

# 4. Production build
npm run build
```

For live database integration and concurrency checks (run against a **dedicated test database**, never production):

```bash
npx tsx scripts/test-interactions-e2e.ts
```

`test-interactions-e2e.ts` verifies:
- **Visitor Identity & Cookie Security**: Signed cookie issuance and tamper rejection.
- **Concurrency & Atomicity**: Concurrent like/view requests and cooldown enforcement.
- **Draft Visibility & Server Trust**: Hiding draft projects and ignoring client-supplied counts.
- **Admin Authorization**: Strict 401 checks and `db.batch` settings/navigation saves.

---

## 🚢 Continuous Integration & Deployment

GitHub Actions workflows under `.github/workflows/`:
- **`ci.yml`**: Runs on pushes and pull requests to `main`. Checks for forbidden stray files, runs `tsc --noEmit`, ESLint, `scripts/test-sanitization.ts`, an advisory Drizzle schema-vs-migration sync check, and `npm run build`.
- **`integration.yml`**: Runs `npm run db:migrate` and `scripts/test-interactions-e2e.ts` against the dedicated `TEST_DATABASE_URL` secret (skipped when the secret is unavailable, such as on fork or Dependabot PRs).
- **`codeql.yml`**: Runs CodeQL static security analysis (`javascript-typescript`).
- **`migrate-prod.yml`**: Manual-only (`workflow_dispatch`) production migration workflow requiring confirmation (`APPLY`), passing CI and integration tests on the target commit SHA, and a direct/non-pooled Neon connection string (take a Neon restore point before running DDL that modifies or removes data).

---

## 📄 License & Credits

- **Source Code**: Licensed under the [MIT License](LICENSE).
- **Artwork & Content**: &copy; Sourav Mitra. All rights reserved.
- **Platform Architecture & Development**: Built and maintained by [Tanmoy Howlader](https://github.com/Tanmoy-141).
