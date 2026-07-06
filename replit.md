# CampusOS — Smart Campus Management System

AI-powered campus management platform for B.Tech colleges with 4 role-based portals.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at /api)
- `pnpm --filter @workspace/campus run dev` — run the frontend (port 19802, proxied at /)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite + Tailwind CSS + shadcn/ui (Wouter for routing)
- API: Express 5 (port 8080 → /api)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec) → `lib/api-client-react`, `lib/api-zod`
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth API contract
- `lib/db/src/schema/` — Drizzle ORM schemas (users, departments, subjects, timetable, attendance, assignments, announcements, results)
- `artifacts/api-server/src/routes/` — Express route handlers (one file per resource)
- `artifacts/campus/src/pages/` — all page components (login, dashboard, attendance, assignments, timetable, announcements, results, ai-assistant, users, departments, subjects)
- `artifacts/campus/src/hooks/use-auth.tsx` — auth context with localStorage token
- `artifacts/campus/src/components/` — layout, sidebar, top-nav, ui/

## Architecture decisions

- Auth uses base64 token `userId:email` stored in localStorage; `setAuthTokenGetter` injects it into all API calls via `lib/api-client-react/src/custom-fetch.ts`
- AI assistant is rule-based (no external LLM) — pattern matches questions about attendance/assignments/announcements/results and queries the DB
- OpenAPI spec renamed `AiChatResponse` → `AiReply` to avoid Orval TS2308 collision
- All DB schemas use Drizzle ORM with `drizzle-zod` for input validation
- Timetable uses `dayOfWeek` enum (lowercase), `classroom` (not `room`); Attendance uses bulk `records` array pattern

## Demo Credentials (password: admin123)

| Role | Email |
|------|-------|
| Super Admin | superadmin@campus.edu |
| Admin (HOD) | admin@campus.edu |
| Faculty | faculty@campus.edu |
| Student | student@campus.edu |

## Product

**Roles:**
- **Super Admin**: full access — departments, users, subjects, timetable, attendance, announcements, results, AI chat
- **Admin (HOD)**: users, subjects, timetable, attendance, announcements, results, AI chat
- **Faculty**: attendance marking, assignment creation/grading, announcements, results entry, AI chat
- **Student**: view attendance %, submit assignments, view timetable/announcements/results, AI chat

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Do not run `pnpm dev` at workspace root (no root dev script)
- Always pass `queryKey` when using `enabled` in hook query options (React Query v5 requires it)
- `UserInput` has no `phone` — use `rollNumber`, `semester`, `batch` for student fields
- `TimetableInput` requires `departmentId` and `semester` (both required fields)
- `AttendanceInput` is bulk (`records: Array<{studentId, status}>`) not per-student
- `AssignmentInput` uses `deadline` (not `dueDate`) and `maxMarks` (not `maxScore`)
- `ResultInput` uses `internalMarks`, `semesterMarks`, `grade` — no `examType/marksObtained/maxMarks/percentage`
- `AnnouncementInput` requires `authorId`
- `AiChatInput` requires `userId`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- API server: dev command uses `tsx watch`, prod uses esbuild bundle at `dist/index.mjs`
