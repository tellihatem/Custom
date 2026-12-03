<p align="center">
  <img src="assets/showcase/cover.png" alt="THODZ Builder: a no-code portfolio builder with in-place editing" width="100%">
</p>

<h1 align="center">THODZ Builder</h1>

<p align="center">
  A no-code portfolio builder: pick one of five templates, edit every element in place, reorder sections by dragging, and keep your work saved as you go.<br>
  Self-hosted with one <code>docker compose up</code>; no external accounts or API keys.
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Prisma 7" src="https://img.shields.io/badge/Prisma_7-2D3748?logo=prisma&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Better Auth" src="https://img.shields.io/badge/Better_Auth-111111">
  <img alt="Zustand" src="https://img.shields.io/badge/Zustand-443E38">
  <img alt="dnd kit" src="https://img.shields.io/badge/@dnd--kit-7c3aed">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

---

## Overview

Freelancers who need a portfolio rarely want to hand-code one, and most builders are either so generic that every result looks the same or so locked down that the first thing you want to change is the thing you can't. THODZ Builder sits in between: five templates with distinct points of view, where every piece of text, every image and every colour can be changed directly on the page.

A website is stored as pages of typed sections (hero, about, skills, projects, experience, contact) with their content kept apart from the theme that renders them. The editor works on that document, records undo history, and saves the whole draft in one transaction with optimistic versioning, so two tabs can't silently overwrite each other.

## Key features

- **Five templates**: Modern Minimal, Creative Bold, Developer Tech, Designer Elegant and Business Professional, each with its own theme, fonts and starting sections.
- **In-place editing**: click any text to edit it, click any image to upload a replacement.
- **Section management**: add hero, about, skills, projects, experience and contact sections; drag to reorder (@dnd-kit); hide or delete them.
- **Style panel**: theme colours (primary, secondary, accent, background, text), typography and layout.
- **Device preview**: desktop, tablet and mobile widths in the editor.
- **Undo and redo** for every edit.
- **Auto-save** with a saved / saving / error indicator; drafts are saved atomically with a version check (`409` when another tab saved first).
- **Accounts** with email and password, plus optional Google and GitHub sign-in, through self-hosted Better Auth.
- **Image uploads** checked by content type (PNG, JPEG, GIF, WebP, up to 10 MB) and stored on local disk.
- **Dashboard** of your websites with draft and published states.

## Visual showcase

> The screens use mock data created through the app's own API: one account with five websites, one per template, for invented people (a product designer, an illustrator, a full-stack engineer, a design studio and a consultant). Project images and avatars were generated for the demo and uploaded through `/api/assets`.

### Walkthrough videos

| Desktop (1280×800) | Mobile (390×844) |
| :---: | :---: |
| [▶ Desktop walkthrough (59s)](assets/showcase/demo-desktop.mp4) | [▶ Mobile walkthrough (29s)](assets/showcase/demo-mobile.mp4) |
| Landing page → sign in → dashboard → open a site → scroll the template → edit text in place → undo → add-section menu → style panel → tablet and phone previews → templates | Landing page → sign in → dashboard → templates |

### Public pages and dashboard

| Screen | Desktop (1440×900) | Mobile (390×844) |
| --- | :---: | :---: |
| **Landing page** | <img src="assets/showcase/desktop-landing.png" width="480"> | <img src="assets/showcase/mobile-landing.png" width="180"> |
| **Sign in** | <img src="assets/showcase/desktop-login.png" width="480"> | <img src="assets/showcase/mobile-login.png" width="180"> |
| **Sign up** | <img src="assets/showcase/desktop-signup.png" width="480"> | <img src="assets/showcase/mobile-signup.png" width="180"> |
| **My websites** | <img src="assets/showcase/desktop-dashboard.png" width="480"> | <img src="assets/showcase/mobile-dashboard.png" width="180"> |
| **Choose a template** | <img src="assets/showcase/desktop-templates.png" width="480"> | <img src="assets/showcase/mobile-templates.png" width="180"> |

Full-page captures: [landing page](assets/showcase/desktop-landing-full.png) · [templates](assets/showcase/desktop-templates-full.png)

### Editor (desktop)

The editor is a desktop tool; it has no phone layout.

| Developer Tech | Modern Minimal |
| :---: | :---: |
| <img src="assets/showcase/desktop-editor-developer-tech.png" width="440"> | <img src="assets/showcase/desktop-editor-modern-minimal.png" width="440"> |
| **Creative Bold** | **Designer Elegant** |
| <img src="assets/showcase/desktop-editor-creative-bold.png" width="440"> | <img src="assets/showcase/desktop-editor-designer-elegant.png" width="440"> |
| **Business Professional** | **Style panel** |
| <img src="assets/showcase/desktop-editor-business-pro.png" width="440"> | <img src="assets/showcase/desktop-editor-style-panel.png" width="440"> |
| **Add a section** | **Projects section** |
| <img src="assets/showcase/desktop-editor-add-section.png" width="440"> | <img src="assets/showcase/desktop-editor-projects.png" width="440"> |
| **Skills section** | **Tablet preview** |
| <img src="assets/showcase/desktop-editor-skills-experience.png" width="440"> | <img src="assets/showcase/desktop-editor-tablet-preview.png" width="440"> |
| **Phone preview** | |
| <img src="assets/showcase/desktop-editor-mobile-preview.png" width="440"> | |

<details>
<summary><b>Full-page captures of each template in the editor</b></summary>

[Developer Tech](assets/showcase/desktop-editor-developer-tech-full.png) ·
[Modern Minimal](assets/showcase/desktop-editor-modern-minimal-full.png) ·
[Creative Bold](assets/showcase/desktop-editor-creative-bold-full.png) ·
[Designer Elegant](assets/showcase/desktop-editor-designer-elegant-full.png) ·
[Business Professional](assets/showcase/desktop-editor-business-pro-full.png)

</details>

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router, standalone output), React 19, TypeScript |
| Styling | Tailwind CSS 4, Lucide icons, a small in-house component library |
| Editor state | Zustand (with undo/redo history), TanStack React Query, @dnd-kit/core and @dnd-kit/sortable |
| API | Route handlers in `src/app/api`, a service layer in `src/server/services`, zod validation in `src/shared/schemas` |
| Data | PostgreSQL through Prisma 7 (migrations in `prisma/migrations`) |
| Auth | Better Auth with sessions in Postgres; optional Google and GitHub OAuth |
| Uploads | Local disk storage (`UPLOAD_DIR`), served through `/api/files/[...key]` |
| Deployment | Docker Compose: Postgres, a one-shot migration job, and the app |

## Getting started

### Option 1: Docker (recommended)

The only requirement is [Docker](https://docs.docker.com/get-docker/) with Compose v2.

```bash
git clone https://github.com/tellihatem/Custom.git
cd Custom
docker compose up -d --build
```

Open <http://localhost:3000> and sign up. No accounts or API keys are needed: Compose starts Postgres, applies the migrations, then starts the app, which generates its auth secret on first start. Uploaded images and the secret live in the `app-data` volume.

To change ports, credentials or enable Google/GitHub sign-in, `cp .env.example .env` and edit it (for example `APP_PORT=3001` if port 3000 is taken).

```bash
docker compose logs -f app            # follow app logs
docker compose down                   # stop (data stays in the db-data volume)
docker compose down -v                # stop and delete all data
```

Development with hot reload, still without Node on the host:

```bash
docker compose -f docker-compose.dev.yml up
```

### Option 2: Local Node.js

Requires Node.js 20+ and a PostgreSQL database.

```bash
cp .env.example .env        # set DATABASE_URL, DATABASE_SSL and BETTER_AUTH_SECRET
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
```

### Environment variables

See [`.env.example`](.env.example) for every variable.

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Postgres connection string (set automatically in Docker) |
| `DATABASE_SSL` | `disable` (local/Docker), `require` (hosted, default), or `verify-full` |
| `BETTER_AUTH_SECRET` | Session signing secret, 32+ characters (generated automatically in Docker) |
| `BETTER_AUTH_URL` | Public URL of the app; sign-ins from other origins are rejected |
| `GOOGLE_CLIENT_ID` / `_SECRET` | Optional Google sign-in |
| `GITHUB_CLIENT_ID` / `_SECRET` | Optional GitHub sign-in |
| `UPLOAD_DIR` | Where uploaded images are stored (default `./data/uploads`) |

`GET /api/health` returns `200` when the app can reach the database.

## Usage

1. Sign up, then choose **New Website** and pick a template.
2. In the editor, click any text to edit it and any image to replace it.
3. Drag sections in the left panel to reorder them; use the eye icon to hide one and **Add** to insert a new one.
4. Open the style panel (toolbar, right toggle) to change colours, typography and layout.
5. Switch between desktop, tablet and phone widths in the toolbar. Changes save automatically; undo and redo are in the toolbar.

## Project status

The editor, accounts, uploads and saving work end to end. Still to come:

- **Publishing**: the **Publish** button doesn't do anything yet. A published snapshot and a public `/s/[slug]` route are planned. Until then, the dashboard's published state is only a flag.
- **Preview** and **Share** in the editor toolbar have no action yet.
- **Settings** in the dashboard sidebar links to a page that doesn't exist yet.
- **Switching templates** on an existing website isn't exposed in the editor yet; the content/theme split in the data model is what will make it safe.

## API routes

All routes except auth, files and health require a session. Request bodies are validated with zod (`src/shared/schemas`). Errors are returned as `{ error, details? }`.

- `GET/POST /api/websites`: list and create websites
- `GET/PUT/DELETE /api/websites/[id]`: manage a website's settings
- `PUT /api/websites/[id]/draft`: save the editor state (pages and sections) in one transaction. Send the `version` you loaded; if someone else saved in the meantime, you get `409`.
- `PUT /api/pages/[id]`: update a page's title or slug
- `POST /api/sections`, `GET/PUT/DELETE/PATCH /api/sections/[id]`: manage a single section (`PATCH` reorders it)
- `POST /api/assets`: upload an image (PNG, JPEG, GIF, WebP; max 10 MB)
- `GET /api/files/[...key]`: serve an uploaded image
- `/api/auth/*`: Better Auth endpoints (sign-up, sign-in, OAuth callbacks, sign-out)
- `GET /api/health`: health check

Server code lives in `src/server/`: `http.ts` provides the `withAuth` wrapper, body parsing and error mapping, and `services/` holds the business logic, with every query scoped to the current user.

## Data model

- **User**, **Session**, **Account**, **Verification**: Better Auth tables
- **Website**: name, slug, template, theme configuration, version, published flag
- **Page**: pages within a website
- **Section**: typed content blocks (hero, about, skills, projects, experience, contact) with content and style as JSON
- **Asset**: uploaded images

## Project structure

```text
src/
├── app/
│   ├── (auth)/             # Sign in, sign up
│   ├── (dashboard)/        # Dashboard layout, my websites, templates
│   ├── api/                # Route handlers
│   └── editor/             # The visual editor
├── components/
│   ├── auth/  dashboard/  editor/  ui/
│   └── sections/           # Hero, About, Skills, Projects, Experience, Contact
├── lib/
│   ├── prisma/  storage/  store/  types/
│   └── templates/          # The five templates: themes and starting sections
├── server/                 # http helpers and services
└── shared/schemas/         # zod schemas shared by client and server
assets/showcase/            # Screenshots, videos and cover for this README
```

## Scripts

- `npm run dev`: start the development server
- `npm run build`: build for production
- `npm run start`: start the production server
- `npm run lint`: run ESLint

## License

This project is private and proprietary.

---

<p align="center">Built by <a href="https://thodz.com">THODZ SOLUTIONS</a> · case study: <a href="https://thodz.com/en/work/thodz-builder">thodz.com/en/work/thodz-builder</a></p>
