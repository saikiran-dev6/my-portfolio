# Shyamala SaiKiran Portfolio

A production-oriented, database-driven portfolio for **Shyamala SaiKiran**, a final-year Bachelor of Technology student in Computer Science and Engineering at Geethanjali College of Engineering and Technology. The website presents practical AI, full-stack, mobile, cloud, and automation learning through real-life problems, transparent project case studies, verified training, and continuous technical growth.

## Portfolio purpose

The portfolio communicates who Shyamala SaiKiran is, what he studies, what he is currently learning, how he approaches real-world problems, which projects he is implementing, and how verified education, training, skills, achievements, certificates, media, and resume records evolve over time. Unverified results, metrics, dates, credentials, and links remain hidden or clearly unavailable.

## Features

- Public routes for Home, About, Education, Journey, Projects, Project Case Studies, Current Work, Skills, Training, Achievements, Certifications, Experience, Future Ideas, Gallery, Resume, Contact, Privacy, and a custom 404 page
- Seven editable project seeds: Agri AI Platform, Backhaul Transport Platform, Universal AI Search Bar, Finance Document Classification, SKYASSIST AI, AI DHA.MAKA, and Crewlio
- Twenty-seven-section project case-study layout with structured features, implementation notes, media, diagrams, reports, presentations, results, and roadmaps
- Dynamic training records for completed CCC platform training and current Agentic AI and AWS Cloud training
- Skill classification using Currently Using, Currently Learning, Previously Explored, and Planning to Learn instead of unsupported percentages
- Protected content studio for profile, education, social links, journey, projects, project sections, features, media, current work, training, learning, experience, achievements, certificates, future ideas, gallery, resume, messages, settings, and SEO
- Add, edit, delete, duplicate, publish, unpublish, feature, unfeature, reorder, search, filter, and preview workflows with destructive-action confirmation
- ChatGPT sign-in controlled by the Sites dispatcher plus a server-side administrator allowlist
- Cloudflare D1 relational persistence and R2 file storage
- Secure image, video, certificate, profile-photo, project-media, and PDF resume upload with MIME and 15 MB limits
- Contact validation, consent, honeypot, same-origin enforcement, privacy-preserving rate limiting, D1 storage, read/unread state, and optional Resend email delivery
- Private-by-default phone visibility controlled by the `show_phone` website setting
- Dynamic metadata, canonicals, Open Graph/X card, sitemap, robots rules, Person/Website/Project/Breadcrumb structured data, and favicon
- Dark/light theme, keyboard navigation, semantic HTML, focus indicators, accessible forms/modals, responsive layouts, and reduced-motion support

## Technology stack

- Next.js App Router API through Vinext, React 19, and strict TypeScript
- Tailwind CSS 4 plus a custom responsive design system
- Lucide icons and Zod validation
- Cloudflare Workers, D1, R2, Drizzle ORM, and generated SQLite migrations
- ChatGPT sign-in through the Sites dispatcher
- Node's built-in test runner
- OpenAI Sites packaging and deployment

## Architecture

Public Server Components read only published records through `lib/data.ts`. `ensureDatabase()` validates the D1 binding, creates missing local tables, upgrades legacy columns safely, applies placeholder-to-verified profile improvements, and inserts seed content only when the related table is empty.

Admin browser interactions use protected route handlers. Every mutation checks the authenticated ChatGPT identity, verifies administrator authorization, enforces the same origin, validates editable columns against a fixed resource map, uses bound D1 statements, and records an activity entry. Files are stored in R2 while their relational metadata remains in D1.

## Folder structure

```text
app/
  admin/                 Protected content studio
  api/                   Contact, admin CRUD, upload, file, and resume routes
  projects/[slug]/       Dynamic 27-section project case studies
  */page.tsx             Public portfolio pages
components/
  admin/ forms/ layout/ projects/ certifications/ common/
db/
  schema.ts              Thirty-table Drizzle schema
drizzle/
  0000_*.sql             Original relational schema
  0001_*.sql             Journey, training, project-content, and growth tables
  0002_*.sql             Extended education, skill, and certificate relations
lib/
  admin/ database/       Authorization, content-resource map, bootstrap and seeds
  data.ts                Typed published-content access
  validation.ts          Shared Zod validation
public/
  og-v2.png              Shyamala SaiKiran social-preview image
tests/
  portfolio.test.mjs     Structural, security, content, database, and route tests
  rendered-html.test.mjs Production-render tests
```

## Prerequisites

- Node.js 22.13 or newer
- npm 10 or newer
- A Sites project with D1 and R2 bindings for hosted operation
- A ChatGPT account email to authorize as administrator
- Optional verified Resend sending domain for contact notifications

## Installation

Windows PowerShell:

```powershell
Set-Location "C:\Users\SUSHMA SHYAMALA\OneDrive\Tài liệu\portifolio 2"
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open `http://localhost:3000`, or the exact local URL printed by Vinext if port 3000 is unavailable.

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | Production | Canonical public origin for metadata, sitemap, and robots rules. |
| `ADMIN_EMAILS` | Admin access | Comma-separated exact ChatGPT sign-in emails permitted to use `/admin`. |
| `RATE_LIMIT_SALT` | Production | Long random secret mixed into privacy-preserving contact connection hashes. |
| `RESEND_API_KEY` | Optional | Resend API credential for enquiry notifications. |
| `CONTACT_NOTIFICATION_EMAIL` | Optional | Inbox that receives new enquiry notifications. |
| `CONTACT_FROM_EMAIL` | Optional | Sender on a Resend-verified domain. |

Never commit `.env.local`. Hosted runtime values belong in Sites environment settings. Logical D1 and R2 bindings are declared as `DB` and `STORAGE` in `.openai/hosting.json`.

## Database

The D1 schema contains 30 relational tables:

`profiles`, `social_links`, `project_categories`, `projects`, `project_technologies`, `project_images`, `project_sections`, `project_features`, `project_media`, `skill_categories`, `skills`, `experiences`, `education`, `journey_items`, `trainings`, `current_work`, `learning_entries`, `achievements`, `future_ideas`, `media_gallery`, `certifications`, `services`, `testimonials`, `contact_messages`, `site_statistics`, `resume_files`, `seo_settings`, `site_settings`, `activity_logs`, and `admins`.

Tables include primary keys, foreign keys, cascade or set-null deletion behavior, timestamps, publication state, display order, slugs where needed, and indexes for common public/admin queries. The existing integer primary-key strategy is preserved for compatibility with the deployed D1 database and generic content studio.

Generate a migration after schema changes:

```powershell
npm run db:generate
```

Inspect the generated SQL in `drizzle/` before deployment.

## Seed commands

Seeds are idempotent and run automatically on the first database-backed request:

```powershell
npm run dev
Start-Process http://localhost:3000
```

The bootstrap creates only missing records. Existing administrator-edited rows are preserved. Legacy placeholder identity records are upgraded only when they still contain the original placeholder values.

## Administrator setup

1. Set `ADMIN_EMAILS` to the exact email used for ChatGPT sign-in.
2. Start or deploy the site.
3. Visit `/admin`.
4. Complete the dispatcher-owned **Sign in with ChatGPT** flow.
5. The first authorized sign-in creates or updates the `admins` record.

There is no public registration, local password, or plaintext credential. To revoke an administrator already stored in D1, set that admin's `active` column to `0` and remove the email from `ADMIN_EMAILS`.

## Phone visibility

The phone number is stored for administrator use but hidden publicly by default. In the admin content studio, open **Website settings**, edit the `show_phone` record, and set its value to `true` only when public display is intended. The phone number is never included in metadata.

## Storage and resume setup

1. Confirm `.openai/hosting.json` declares the `STORAGE` R2 binding.
2. Sign in at `/admin`.
3. Select an upload purpose and choose a JPEG, PNG, WebP, PDF, MP4, or WebM under 15 MB.
4. Copy the returned R2-backed asset URL into the related profile, project, certificate, gallery, or media record.
5. Selecting **Resume PDF** deactivates the previous resume and publishes the new active file.

Public resume downloads use `/api/resume/download` and increment the download counter. When no resume is available, the public page displays **Resume will be available soon** and no broken download action.

## Contact email setup

Messages are stored even when email delivery is disabled. To enable notifications, verify a sender domain in Resend and configure all three values:

```powershell
$env:RESEND_API_KEY="your-resend-api-key"
$env:CONTACT_NOTIFICATION_EMAIL="your-inbox@example.com"
$env:CONTACT_FROM_EMAIL="Portfolio <portfolio@your-verified-domain.example>"
```

Use Sites environment settings rather than shell variables for production.

## Development and validation

```powershell
npm run dev
npm run lint
npm run typecheck
npm test
npm run build
npm run test:render
```

`test:render` requires a successful production build in `dist/`.

## Deployment

1. Install dependencies and run lint, type checking, tests, and the production build.
2. Confirm all generated migrations are committed.
3. Commit and push the exact validated source to the Sites repository.
4. Package the matching `dist/`, `.openai/hosting.json`, and `drizzle/` output.
5. Save a Sites version and deploy it privately unless a broader access policy is explicitly approved.
6. Configure `NEXT_PUBLIC_APP_URL`, `RATE_LIMIT_SALT`, `ADMIN_EMAILS`, and optional Resend values in Sites.
7. Redeploy after environment-variable changes.

## Troubleshooting

- **Admin unauthorized:** match `ADMIN_EMAILS` to the exact ChatGPT account email.
- **D1 unavailable:** confirm `.openai/hosting.json` declares `"d1": "DB"`.
- **Uploads return 503:** confirm the `STORAGE` R2 binding is provisioned.
- **Resume returns 404:** upload an active PDF from the admin asset uploader.
- **Messages store but email is absent:** configure all three Resend variables and verify the sender domain.
- **A new admin field reports a missing column:** generate/apply the latest Drizzle migration and restart the local server.
- **Build stalls in OneDrive:** allow synchronization to finish and rerun the command without deleting source files.

## Remaining personal details

The following remain intentionally unpublished until supplied through `/admin`: profile photograph, expected graduation year, current semester, university affiliation, CGPA, college location, CCC URLs/name/dates/certificate, current-training organization/dates/profile/certificate, exact skill proficiency, confirmed project statuses/progress/dates, screenshots, repositories, demos, reports, presentations, achievements, certificates, and resume PDF.
