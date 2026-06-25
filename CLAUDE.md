# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
EventHub is a full-stack event ticket booking platform built for QA training. Users can browse events, book tickets, manage bookings, and create events. Each user operates in an isolated sandbox — all events and bookings are scoped to the authenticated user.

## Tech Stack
- **Frontend**: Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, React Query v5
- **Backend**: Express.js, Prisma ORM, MySQL 8+
- **Auth**: JWT (7-day expiry) stored in `localStorage` as `eventhub_token`
- **Testing**: Playwright E2E (Chromium only), targeting the **live hosted site** at `https://eventhub.rahulshettyacademy.com`

## Commands

```bash
# From repo root (eventhub/)
npm run dev          # Start frontend (3000) + backend (3001) concurrently
npm run setup        # Install all dependencies (frontend + backend)
npm run seed         # Seed 10 static events into the database
npm run migrate      # Run Prisma migrations (dev)
npm run db:push      # Push Prisma schema without migration history

npm run test                                                    # Run all Playwright tests
npm run test:ui                                                 # Playwright with interactive UI
npm run test:report                                             # Open last HTML report
npx playwright test tests/<file>.spec.js --reporter=line        # Run a single test file
npx playwright test tests/<file>.spec.js --headed --reporter=line  # Run headed (visible browser)

# From backend/ directory
npm run prisma:studio     # Open Prisma Studio (DB GUI)
npm run seed              # Seed directly from backend/
```

### Environment Setup
- `backend/.env` — copy from `backend/.env.example`. Requires `DATABASE_URL`, `JWT_SECRET`, `PORT=3001`, `CORS_ORIGIN=http://localhost:3000`
- `frontend/.env.local` — copy from `frontend/.env.local.example`. Requires `NEXT_PUBLIC_API_URL=http://localhost:3001/api`

## Architecture

### Backend: Layered Pattern
```
Routes → Controllers → Services → Repositories → Prisma → MySQL
```
- **Routes** (`src/routes/`): Wire HTTP verbs to controllers, apply `authMiddleware` (all routes require JWT), run validators
- **Controllers** (`src/controllers/`): Extract req params, call service, return `{ success, data, message }` JSON
- **Services** (`src/services/`): Business logic and FIFO pruning; throw typed errors from `src/utils/errors.js`
- **Repositories** (`src/repositories/`): All Prisma queries; no business logic
- **Error types**: `NotFoundError` (404), `ForbiddenError` (403), `ValidationError` (400), `InsufficientSeatsError` (400) — `errorHandler` middleware maps these automatically

API base: `http://localhost:3001/api`
Swagger docs: `http://localhost:3001/api/docs`
Health check: `http://localhost:3001/api/health`

### Frontend: Next.js App Router
All pages are under `frontend/app/` with client-side data fetching via React Query hooks.
- **Auth**: `AuthProvider` in `lib/hooks/useAuth.tsx` — wraps the entire app via `layout.tsx → Providers → AuthGuard → AppShell`. Token validated on mount via `GET /api/auth/me`.
- **API client**: `lib/api/client.ts` — thin `fetch` wrapper that reads `NEXT_PUBLIC_API_URL`. Attaches JWT from `localStorage` via `authApi.js`/`eventsApi.js`/`bookingsApi.js` helpers.
- **Hooks**: `useEvents.ts`, `useBookings.ts`, `useAuth.tsx` wrap React Query for server state.

### Key Architectural Details (Non-Obvious)

**Per-user seat isolation**: `availableSeats` in the DB is the global count. The API never decrements it for bookings by regular users — instead, `eventService.withPersonalSeats()` computes each user's personal available seats by subtracting their own booked quantities at query time. The DB `availableSeats` only decrements in the `sameEventFallback` edge case during FIFO pruning.

**FIFO pruning**:
- Max 6 user-created (dynamic) events per user — oldest is auto-deleted on overflow
- Max 9 bookings per user — oldest is auto-deleted on overflow (prefers deleting a booking for a *different* event than the one being booked)

**Static vs dynamic events**: `isStatic: true` events are seeded and immutable (cannot be edited or deleted, owned by no user). `isStatic: false` events are user-created and scoped to their creator.

**Booking reference format**: `<first-char-of-event-title-uppercase>-<6 alphanumeric chars>` (e.g. `T-A3B2C1` for a "Tech Summit" event).

**Refund eligibility**: Client-side only — quantity === 1 → eligible, quantity > 1 → not eligible. No backend enforcement.

**Cross-user access**: Accessing another user's booking returns 403 "Access Denied" (not 404).

## API Endpoints Summary
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register, returns JWT |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Validate token |
| GET | `/api/events` | List events (paginated, filterable by category/city/search) |
| GET | `/api/events/:id` | Get event by ID |
| POST | `/api/events` | Create event |
| PUT | `/api/events/:id` | Update event (owner only, dynamic only) |
| DELETE | `/api/events/:id` | Delete event (owner only, dynamic only) |
| GET | `/api/bookings` | List user's bookings (paginated) |
| GET | `/api/bookings/:id` | Get booking by ID |
| GET | `/api/bookings/ref/:ref` | Get booking by reference code |
| POST | `/api/bookings` | Create booking |
| DELETE | `/api/bookings/:id` | Cancel (delete) a booking |
| DELETE | `/api/bookings` | Clear all bookings for current user |
| GET | `/api/health` | DB + server health check |
| GET | `/api/config` | Feature flags (`showExploreLinks`) |

## Testing Conventions
- Test files: `tests/<feature-name>.spec.js`
- Tests run against the **live hosted URL** (`https://eventhub.rahulshettyacademy.com`), not localhost
- Test account: `rahulshetty1@gmail.com` / `Magiclife1!`
- Tests must be fully self-contained: login → clear state → action → assert
- Locator priority: `data-testid` > role > label/placeholder > ID > CSS class
- No `page.waitForTimeout()` — use `expect().toBeVisible()`
- Follow guidelines in `.claude/docs/playwright-best-practices.md`

## Custom Slash Commands (Agents)
- `/generate-tests <feature>` — AI Test Automation Engineer: generates Playwright tests
- `/review-tests <file>` — AI Code Reviewer: reviews test code quality
- `/create-scenarios <area>` — AI Functional Tester: creates test scenario documents
- `/test-strategy <scenarios>` — AI Test Architect: assigns tests to optimal pyramid layers

## Skill Documents
- `.claude/docs/playwright-best-practices.md` — Playwright testing standards
- `.claude/docs/eventhub-domain.md` — Domain knowledge and business rules
