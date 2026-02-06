## ADS AI — MyMovieList

A Letterboxd-inspired movie discovery and tracking platform developed as part of the **Automation and Software Development (ADS)** course. This academic project demonstrates modern full-stack development practices with a primary focus on **DevOps automation, CI/CD pipelines, and collaborative software engineering**.

### Project Overview

MyMovieList is a social movie platform where users can discover films, write reviews, create custom lists, track their watchlist, and receive personalized recommendations. Built with Next.js 16 and Supabase, the application emphasizes performance, scalability, and developer experience through automated workflows.

**Academic Context:** Developed by a team of 6 Master's students in Computer Engineering to showcase the integration of modern DevOps practices into a real-world web application, including automated testing, preview deployments, health checks, and production rollbacks.

### Core Features

**Movie Discovery & Tracking**
- Browse 5000+ movies from TMDB with detailed metadata (cast, crew, trailers, posters)
- Advanced search with filters (genre, year, rating, runtime) and sorting options
- Personal watchlist management
- Diary feature to track watched movies with dates

**Social & Community**
- Write and share movie reviews with 0.5-5 star ratings
- Create custom public/private movie lists
- Follow other users and discover their favorite films
- Comment on reviews and lists

**User Experience**
- Fast, responsive UI with React Server Components
- Smooth horizontal carousels powered by Embla
- Dark mode optimized design with Tailwind CSS
- Google OAuth and email/password authentication

### DevOps & CI/CD Achievements

The primary objective of this project was to establish a robust **DevOps workflow** for team collaboration and continuous delivery:

**Automated Quality Gates**
- ESLint validation on every merge request and commit to main/dev branches
- Prevents merging of code with linting errors

**Preview Deployments**
- Automatic Vercel preview environments for each merge request
- Preview URLs posted directly to GitLab MR comments for easy team review
- Isolated environments for testing changes before production

**Production Pipeline with Safety Nets**
- Automated production deployments to Vercel on main branch
- Post-deployment health checks validate the deployment
- **Automatic rollback** if health checks fail (zero-downtime guarantee)

**Branch Strategy & Promotion**
- Dev → Main promotion workflow with manual approval gates
- Enforces code review and testing before production

**Documentation Automation**
- TypeDoc generation (HTML + Markdown) integrated into CI pipeline
- GitLab Pages hosting for auto-generated API documentation

**Pipeline Metrics**
- 7 stages: check, preview, promote, production, verify, rollback, docs
- Average deployment time: ~2-3 minutes
- Full audit trail of all deployments via GitLab CI history

**Learn More:** See [DOC/CI_PIPELINE.md](DOC/CI_PIPELINE.md) for detailed pipeline documentation.

### Technical Highlights
- Next.js 16 App Router with React Server Components (RSC)
- Supabase Auth with SSR-safe cookie sessions
- PostgreSQL database with optimized views and RLS policies
- Tailwind CSS v4 with custom design tokens
- TypeScript strict mode throughout

### Repository layout
- App source: [adsai](adsai)
- Project documentation: [DOC](DOC)
- UI mockups and planning: [MOCKUPS](MOCKUPS)
- Requirements: [REQ](REQ)

### Getting started
1) Install dependencies

```bash
cd adsai
npm install
```

2) Configure environment variables

**⚠️ Security Warning:** Never commit `.env` or `.env.local` files to version control. These files contain sensitive credentials.

Copy the example file and configure with your credentials:

```bash
cp .env.example .env.local
```

Then edit `.env.local` with your actual values:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
TMDB_API_KEY=your_tmdb_api_key
```

**Getting Credentials:**
- **Supabase:** Create a free project at [supabase.com](https://supabase.com) and find keys in Project Settings → API
- **TMDB:** Register at [themoviedb.org](https://www.themoviedb.org/settings/api) to get a free API key

3) Run the development server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Available scripts
From [adsai](adsai):
- `dev` – start the dev server
- `build` – production build
- `start` – run the production server
- `lint` – run ESLint
- `docs:ai` – generate documentation via the AI script

### Tech stack
- Next.js 16, React 19, TypeScript
- Tailwind CSS
- Supabase (database + auth)
- Embla Carousel

### Architecture & Database

**Server Components First**
- All pages default to React Server Components for optimal performance
- Client components only where interactivity is required (forms, carousels)
- Server Actions for mutations (create review, add to list, etc.)

**Database Schema (Supabase/PostgreSQL)**
- `movies`, `genres`, `people` (actors/directors), `movie_credits`
- `profiles` (synced with auth.users via database trigger)
- `reviews` (ratings + text + watched date)
- `lists`, `list_items`, `list_saves`
- `watchlist`, `follows`, `comments`
- Optimized with materialized views (`movie_stats_view`) and RLS policies

**Authentication Flow**
- Email/password and Google OAuth via Supabase Auth
- SSR-safe sessions with `@supabase/ssr` cookie management
- Automatic username generation for OAuth users (with UUID suffix for uniqueness)
- Middleware refreshes auth tokens on every request

### CI/CD Pipeline

The GitLab CI pipeline ([.gitlab-ci.yml](.gitlab-ci.yml)) orchestrates our entire DevOps workflow:

**Pipeline Flow:**
```
Merge Request → Lint Check → Build Preview → Deploy Preview → Notify MR
                                                                    ↓
Dev Branch ────────────────────────────────────────────→ Manual Promote
                                                                    ↓
Main Branch → Production Deploy → Health Check → Auto Rollback (on failure)
```

**Key Jobs:**
- `test_suite`: Runs `npm run lint` to enforce code quality
- `deploy_preview`: Builds and deploys isolated preview to Vercel
- `notify_mr`: Posts preview URL as MR comment via GitLab API
- `promote_to_main`: Manual git merge from dev to main
- `deploy_production`: Production deployment to Vercel
- `health_check`: HTTP health check against production URL
- `auto_rollback`: Reverts to previous version if health check fails
- `pages`: Generates TypeDoc documentation for GitLab Pages

**Required CI/CD Variables (GitLab Settings):**
- `VERCEL_TOKEN`: Vercel authentication token
- `GITLAB_API_TOKEN`: GitLab personal access token for MR comments

**Artifacts:**
- `preview_url.txt`: Preview deployment URL
- `public/`: Generated TypeDoc documentation

### Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB.

![TMDB Logo](https://www.themoviedb.org/assets/2/v4/logos/v2/blue_short-8e7b30f73a4020692ccca9c88bafe5dcb6f8a62a4c6bc55cd9ba82bb2cd95f6c.svg)

**Movie data provided by [The Movie Database (TMDB)](https://www.themoviedb.org/)**

