# Competency Framework Tool — Product Specification

> Source of truth for the build. Every Claude Code session should be pointed at this document. If a decision isn't covered here, ask before guessing.

**Revision 3** — Skills and categories move from department-scoped to company-scoped. New `department_skills` join table determines which skills each department uses. `expected_scores` remain role-keyed (which implicitly carries department) but now reference the central skill library. Wizard reorganised to build the library first, then assign to departments. Global ordering for categories and skills.

**Revision 2** — Added review cadences, skill snapshotting on reviews, employee lifecycle (status/end_date), manager-change rule, "not applicable" scores, agreed scores from review meetings, blind review mode, employee level history, SSO via Supabase Auth, bulk user import, mobile-first review flow. New §13 "Considered but deferred" section.

---

## 1. Product vision

A web-based competency framework tool that lets companies define the skills they expect from each role at each level, run review cycles where employees and managers score against those expectations, and surface skills gaps that inform training and hiring decisions.

**One-liner:** *Define what good looks like at every level. Track who's there, who's close, and where the gaps are.*

### Primary goals
- Companies define a competency framework that's customised to how *they* work — not a generic template.
- Employees and their line managers complete structured reviews against that framework.
- Admins get a clear picture of where skill strengths and gaps sit across the organisation, by department, role, and level.

### Why this isn't just a Google Sheet
- Spreadsheets don't track progress over time.
- Spreadsheets don't aggregate gaps across an org.
- Spreadsheets don't enforce permissions.
- Spreadsheets don't make the setup process *guided* — a thing this tool will do explicitly.

---

## 2. Users & permissions

Three role types. A single person can hold multiple roles (e.g. an employee who also manages other employees).

| Role | What they can do |
|---|---|
| **Admin** | Configure company settings, departments, the framework, create review cycles, see all dashboards and aggregated insights. Manage users and assignments. Reassign managers mid-cycle if needed. |
| **Line Manager** | See and review their direct reports. Fill out manager scores during a review cycle. View their team's progress over time. Cannot see employees outside their reporting line. |
| **Employee** | Complete self-reviews. View their own progress over time. See their role's expected scores. Cannot see other employees' data. |

**Key combinations:**
- Most line managers are *also* employees.
- An admin is *not* automatically a manager — they get system-wide read access but only manage direct reports if explicitly assigned.

**Multi-tenancy:** Every row in every table is scoped to a `company_id`. Cross-company data leaks must be impossible. Enforced via Supabase Row Level Security (RLS) on every table.

---

## 3. Tech stack

- **Framework:** Next.js 15 (App Router), TypeScript, React Server Components by default, Client Components only where interactivity demands it.
- **Database & Auth:** Supabase (Postgres, Auth, RLS).
- **Auth providers:** Email/password + **Google SSO** + **Microsoft SSO** from day one (Supabase Auth handles all three with minimal config).
- **ORM/query layer:** Supabase client + typed queries generated from the schema (`supabase gen types`).
- **Styling:** Tailwind CSS v4.
- **Component library:** shadcn/ui (copy-paste components, fully owned in the repo, easy to customise).
- **Forms:** React Hook Form + Zod for validation.
- **Charts:** Recharts.
- **CSV parsing (bulk import):** Papaparse.
- **Hosting:** Vercel.
- **Email (deferred):** Resend, added when notifications are built.

---

## 4. Data model

The model below is the MVP shape. Names use `snake_case`. Every table has `id` (uuid), `created_at`, `updated_at` unless otherwise noted.

### Tenancy & users

```
companies
  - id, name, slug
  - blind_review_mode (boolean, default true)
    — when true, neither party sees the other's scores until both have submitted
  - created_at

users (linked to auth.users via id)
  - id (uuid, matches auth.users.id)
  - company_id (fk → companies)
  - email, full_name
  - is_admin (boolean)
  - auth_provider (text) — 'email' | 'google' | 'microsoft' (informational)

user_invitations
  - id, company_id, email, invited_by_user_id
  - role_assignment (jsonb — captured at invite time, applied on accept)
  - status (pending | accepted | revoked)
  - token, expires_at
```

### Org structure

```
departments
  - id, company_id, name, description
  - levelling_framework_id (fk → levelling_frameworks)

roles
  - id, company_id, department_id, name, description

employees
  - id, company_id, user_id (fk → users), role_id (fk → roles)
  - level_id (fk → levels)
  - line_manager_employee_id (self-fk, nullable)
  - start_date, end_date (nullable)
  - status ('active' | 'archived')
    — 'archived' employees retain all historical reviews but are excluded
      from active dashboards and new cycle assignment

employee_history
  - id, employee_id, role_id, level_id
  - line_manager_employee_id (nullable)
  - effective_from (date), effective_to (date, nullable)
    — current state has effective_to = null
  - change_reason (text, nullable)
    — Always append a new history row when role_id, level_id, or
      line_manager_employee_id changes on the employees table.
      Implement via a Postgres trigger.
```

### Levelling framework

```
levelling_frameworks
  - id, company_id, name
  - scope ('global' | 'department')
  - department_id (nullable, fk → departments)

levels
  - id, levelling_framework_id, name, position (int)
```

### Skills library (company-wide)

Skills and categories live at the **company level** as a central library. Each department picks which skills from the library apply to it. The same skill can be used by many departments, with each department defining its own expected scores per role and level.

```
skill_categories
  - id, company_id, name, description, position (int)
    — global ordering across the company

skills
  - id, company_id, skill_category_id
  - name, description, position (int)
    — global ordering within the category
  - is_archived (boolean, default false)
    — soft delete; archived skills don't appear in new reviews but
      old reviews remain valid (snapshots preserve them)

department_skills
  - id, department_id, skill_id, created_at
    — join table; presence of a row means "this department uses this skill"
    — unique constraint on (department_id, skill_id)
```

> **What this enables:** "Communication" exists once in the company library. Sales, Consulting, and Engineering can all opt in. Each of those departments then defines its own expected scores for Communication per role and level — autonomy preserved, definition shared.

> **Adding a new skill** to the library does not automatically apply it to any department. An admin must explicitly add it to each department that should use it (via the `department_skills` table). This is intentional — new skills should never silently appear in a department's framework.

> **Empty categories per department:** if a department uses none of the skills in a given category, that category does not display for that department. Categories themselves are not joined per department — they are always company-wide; visibility is driven by whether any skills in the category are selected.

### Expected scores

```
expected_scores
  - id, company_id, skill_id, role_id, level_id, expected_score (int 1–5)
    — one row per (skill × role × level)
    — department is implicit via role.department_id
    — constraint: the role's department must have the skill in department_skills,
      enforced via a Postgres trigger on insert/update
```

### Scoring scale

```
scoring_scales
  - id, company_id, name (default "Conscious Competence Ladder")
  - is_default (boolean)

scoring_scale_points
  - id, scoring_scale_id, value (int), label, description
```

### Review cadence & cycles

```
review_cadences
  - id, company_id, name (e.g. "Annual", "Quarterly", "Probation")
  - interval_months (int) — 3, 6, 12, etc.
  - default_duration_days (int)
  - is_default (boolean)
    — overlapping cadences allowed

review_cycles
  - id, company_id, review_cadence_id (nullable — ad-hoc cycles allowed)
  - name (e.g. "H1 2026 Reviews")
  - start_date, end_date
  - status (draft | active | closed)
```

> **Auto-generation of next cycle:** out of scope for MVP.

### Reviews

```
reviews
  - id, company_id, review_cycle_id, employee_id
  - role_id, level_id (snapshot at time of review)
  - self_status (not_started | in_progress | submitted)
  - manager_status (not_started | in_progress | submitted)
  - self_submitted_at, manager_submitted_at
  - manager_employee_id
    — current assignee; admin can reassign while review is in progress.
      Snapshotted to the current assignee when the manager review is submitted.
  - agreed_meeting_held_at (timestamp, nullable)

review_scores
  - id, review_id, skill_id

  — Snapshots (set when the review is created from the live framework):
  - skill_name_snapshot (text)
  - skill_description_snapshot (text)
  - skill_category_name_snapshot (text)
  - expected_score_snapshot (int)

  — Self
  - self_score (int 1–5, nullable)
  - self_not_applicable (boolean, default false)
  - self_notes (text, nullable)

  — Manager
  - manager_score (int 1–5, nullable)
  - manager_not_applicable (boolean, default false)
  - manager_notes (text, nullable)

  — Agreed (set after the review meeting)
  - agreed_score (int 1–5, nullable)
  - agreed_not_applicable (boolean, default false)
  - agreed_notes (text, nullable)
  - agreed_by_employee_id (fk → employees, nullable)
  - agreed_at (timestamp, nullable)
```

> **"Not applicable" semantics:** if `self_not_applicable = true`, `self_score` must be null. Same for manager and agreed. Enforce via DB check constraint.

> **Blind review behaviour:** when `companies.blind_review_mode = true`, neither party's scores or notes are returned by RLS policies until *both* `self_status` and `manager_status` are `submitted`. Once both submitted, scores become visible to both parties and the agreed-score editor opens.

### Audit & history

`employee_history` handles role/level/manager history. A full audit log table is deferred.

---

## 5. Row Level Security (RLS)

Every table must have RLS enabled. The pattern:

```sql
create function auth.user_company_id()
returns uuid
language sql
stable
as $$
  select company_id from public.users where id = auth.uid()
$$;

create policy "Users see only their company's data"
on public.departments
for select using (company_id = auth.user_company_id());
```

Layered policies for sensitive data:
- **Employees table:** an employee can SELECT their own row, their line manager can SELECT their direct reports, admins can SELECT all. Archived employees only visible to admins and to managers who managed them at the time.
- **Reviews table:** employee can SELECT/UPDATE their own review (only `self_*` fields). Manager can SELECT/UPDATE `manager_*` fields for reviews where they are the current `manager_employee_id`. Admin can SELECT all and reassign `manager_employee_id` while review is in progress. After submission, score fields are immutable except via the agreed-score path.
- **Review scores under blind mode:** when `companies.blind_review_mode = true`, RLS hides the other party's `*_score`, `*_notes`, and `*_not_applicable` fields until both statuses are `submitted`.
- **Agreed score fields:** SELECT visible to employee + assigned manager + admins once set. UPDATE only by the assigned manager (with admin override).
- **Framework definitions (skill_categories, skills, department_skills, expected_scores, levelling_frameworks, levels):** all employees can SELECT within their company. Only admins can INSERT/UPDATE/DELETE.

Write these as SQL migrations from day one.

---

## 6. MVP scope (in / out)

### In scope
- Company sign-up (first user becomes admin, creates company).
- **Auth: email/password, Google SSO, Microsoft SSO.**
- Inviting users by email (token-link based; copy invite link from UI for MVP — actual email delivery deferred with notifications).
- **Bulk user import via CSV** (with column mapping UI, validation, preview before commit).
- Department CRUD.
- Levelling framework setup, with guided choice between global and per-department.
- **Company-wide skills library** (categories + skills), CRUD.
- **Per-department skill selection** — admins assign which library skills apply to each department.
- Expected score matrix editor (role × level × selected-skills grid, per department).
- Role CRUD within departments.
- Employee assignment to role + level + line manager.
- **Employee status management** (active / archived) and end date.
- **Admin ability to reassign a review's manager mid-cycle.**
- **Review cadences** (admin-defined, e.g. quarterly / annual / probation, overlapping allowed).
- Review cycle creation by admin (manually, optionally based on a cadence).
- Self-review flow (employee fills scores + notes per skill, with "not applicable" option).
- Manager review flow.
- **Blind review mode** (company-level setting, default ON).
- Side-by-side score comparison once both submitted.
- **Agreed-score capture** post-review-meeting.
- Employee progress view: their scores over multiple cycles (uses agreed score where available, else manager score).
- **Employee level/role history** (auto-tracked via trigger; visible on profile).
- Admin dashboard: top-line stats, completion rates, basic gap heatmap by department.
- **Mobile-first design for the review flow specifically.** Other admin screens can be desktop-first for MVP.

### Out of scope for MVP (deferred — see §13 for rationale)
- Notifications (in-app or email).
- Email delivery of invitations (manual link copy only for MVP).
- Score weighting.
- 360 / peer reviews.
- Goal setting and development plans tied to gaps.
- Multiple scoring scales per company.
- Custom review questions beyond skill scoring + notes.
- Auto-generation of next review cycle.
- Integrations (HRIS, ATS).
- Export to PDF/Excel.
- Full audit log table.
- Multi-language UI.
- Per-department ordering of categories and skills (global ordering only in MVP).
- "Locked" skill expectations (Option B-style enforced consistency).

---

## 7. The guided framework setup flow

This is the bit that has to feel *thoughtful*.

**Step 1: Departments**
- "What departments does your company have?" Add 1+.

**Step 2: Levelling framework — the key decision**
- "Do all your departments share the same career levels, or do different departments have different progressions?"
- **One framework for everyone:** create a single levelling framework, all departments inherit it.
- **Different frameworks per department:** create a framework per department.

**Step 3: Levels**
- Define levels per framework. Defaults provided (Junior, Mid, Senior, Lead, Director), fully editable.

**Step 4: Build your company skills library**
- "Define the skills your company cares about. You'll assign them to departments in the next step."
- "Start from a template" (pre-loaded with the Project Manager / Consulting framework — Delivery, Consulting, Leadership categories and their skills) or "Start from scratch".
- Add categories. Within each category, add skills with name + description.
- Skills are created at the company level. They are not yet visible to any department.

**Step 5: Assign skills to departments**
- "Which skills apply to each department?"
- For each department, multi-select from the library. The Consulting department in the template starts with all template skills pre-selected.
- Skills can be added or removed per department at any time post-wizard.

**Step 6: Roles & expected scores**
- For each department: add roles (job families).
- For each role, fill the expected score matrix using the skills selected in step 5: skill × level → expected score (1–5). Bulk-fill helpers ("set this whole row to 3", "copy column").

**Step 7: Review cadence (optional)**
- "How often do you run reviews?" Default cadence selectable. Can be set or changed later.

**Step 8: Done — invite users**
- "Your framework is ready. Now invite your employees." Single-invite or CSV bulk import.

The wizard is **resumable**. All steps are independently editable post-wizard from the admin section.

---

## 8. Page-by-page feature list

Routes use Next.js App Router conventions. `(group)` = route group (no URL impact). Auth-guarded routes live under `(app)`.

```
/                                  → marketing/landing (very minimal)
/login                             → sign in (email, Google, Microsoft)
/signup                            → company sign-up (creates company + first admin)
/invite/[token]                    → accept invite (sets password OR signs in with SSO)

/(app)/dashboard                   → role-dependent home
  - Employee: my reviews, my progress, my expected vs actual
  - Manager: my team's review status + my own
  - Admin: company-wide stats

/(app)/reviews
  /(app)/reviews/[reviewId]        → fill / view a review (mobile-first)
  /(app)/reviews/[reviewId]/compare → side-by-side once both submitted
  /(app)/reviews/[reviewId]/agreed  → manager records agreed scores post-meeting

/(app)/me
  /(app)/me/progress               → my historical scores per skill
  /(app)/me/history                → my level/role/manager history

/(app)/team                        → managers only
  /(app)/team/[employeeId]         → an employee's profile + history (manager view)

/(app)/admin                       → admin only
  /(app)/admin/skills              → company skills library (categories + skills)
  /(app)/admin/departments         → department CRUD + skill selection per department
  /(app)/admin/levelling           → levelling framework(s) editor
  /(app)/admin/roles               → roles CRUD + expected score matrix per role
  /(app)/admin/people              → users, employees, line manager assignments, archive
  /(app)/admin/people/import       → CSV bulk import wizard
  /(app)/admin/cadences            → review cadences CRUD
  /(app)/admin/cycles              → review cycles; kick off, monitor, close, reassign managers
  /(app)/admin/insights            → gap heatmaps, completion rates
  /(app)/admin/settings            → company settings (blind review mode, default scoring scale, etc.)
  /(app)/admin/setup               → the guided wizard (§7), only for first-time setup
```

> Note the route change: `/admin/framework` (old) is now `/admin/skills` (for the company library), with per-department skill selection on the department detail page, and the expected score matrix lives on the role detail page. This reflects the new mental model where skills are central and departments draw from them.

---

## 9. Design direction

This is not a generic SaaS dashboard. We want it to feel **calm, considered, and grown-up** — closer to Linear or Height than Workday.

### Principles
- **Typography does the heavy lifting.** Inter or Geist, strong type scale, generous line height.
- **Restrained palette.** One primary accent, neutral grayscale, semantic colours for status. No gradients, no decorative illustrations.
- **Density over sparsity, but with rhythm.** Data-dense screens pack information without feeling crammed.
- **Components from shadcn/ui, customised.** Adjust border radius, spacing, and typography to feel distinctive.
- **No emojis in the UI.** Icons (lucide-react) used sparingly for function only.
- **Subtle motion only.** Interactive transitions only — no entrance animations.
- **Dark mode from day one.** Both modes designed, not just inverted.

### Colour direction (starting point)
- Background: near-white (`#FAFAFA`) light / near-black (`#0A0A0A`) dark
- Primary: a single confident accent (suggest deep indigo or forest green, not blue)
- Status: muted forest-green / ochre / brick for good / warning / danger

### Key UI moments to nail
- **The skills library editor** — a clear two-pane view (categories left, skills within selected category right). Should feel like managing a well-organised list, not a database.
- **The per-department skill picker** — show the full library grouped by category, with checkboxes; show counts ("Delivery: 5 of 8 selected"). Adding/removing skills here should be reversible and obvious.
- **The expected score matrix editor** — tight grid, inline editing, keyboard navigable. Only shows skills the department has selected.
- **The review form** — long but never overwhelming. One category at a time, autosave constantly. **Mobile-first.**
- **The gap heatmap** — coloured cells that tell a story at a glance.
- **The CSV import** — clear preview, validation errors inline per row, undo before commit.

---

## 10. Project conventions

- **TypeScript strict mode on.** No `any`. Use `unknown` and narrow.
- **Server actions** for mutations.
- **Zod schemas live alongside server actions**, reused on the client for form validation.
- **Components folder structure:**
  ```
  components/
    ui/          → shadcn primitives
    [feature]/   → domain-specific components by feature
  ```
- **Server-only modules** marked with `import 'server-only'`.
- **Supabase clients:**
  ```
  lib/supabase/
    server.ts    → for Server Components / actions
    client.ts    → for Client Components
    admin.ts     → service-role client, trusted server contexts only
  ```
- **Migrations** in `supabase/migrations/`. Every schema change is a migration.
- **Triggers** (e.g. employee_history append, expected_scores department-skill validation) live in migrations alongside the tables they support.
- **Seed script** at `supabase/seed.sql` — demo company pre-loaded with the centralised skills library populated with the Project Manager / Consulting framework, the Consulting department opted into all of it, and an expected scores matrix filled for the Project Manager role.
- **Naming:** route segments and folders `kebab-case`, component files `PascalCase`, functions/variables `camelCase`, database `snake_case`.

---

## 11. Phasing for the build

Each phase produces something runnable. We don't move on until the current phase is solid.

- **Phase 1 — Scaffold.** Project setup, Supabase wired up, auth (email + Google + Microsoft), sign-up creates company + admin, all routes stubbed, design system established, full schema + RLS + triggers migrations applied, seed script working.
- **Phase 2 — Admin framework setup.** Departments, levelling frameworks, guided wizard, **company skills library, per-department skill selection**, roles, expected score matrix editor, cadences, company settings.
- **Phase 3 — People & cycles.** Invite users (link copy), CSV bulk import, employee assignment + status management, review cycle creation, manager reassignment.
- **Phase 4 — Reviews flow.** Self-review and manager-review forms (mobile-first), autosave, submission, blind-mode enforcement, side-by-side comparison, agreed-score capture.
- **Phase 5 — Progress & insights.** Employee progress view, level history view, manager team view, admin gap heatmap and completion stats.
- **Phase 6 — Polish.** Empty states, error states, loading states, full mobile responsiveness audit, accessibility audit, performance pass.

---

## 12. Non-goals (firm)

These are not coming back in MVP:
- Full HR system functionality.
- Recruitment / ATS features.
- Anonymous or peer reviews.
- Integrations of any kind.
- Multi-language UI.

If a feature isn't in §6 (in scope), it's out — unless explicitly added to this document.

---

## 13. Considered but deferred (future development areas)

Documented so future-us doesn't re-debate these from scratch.

- **Notifications (in-app + email).** Valuable, not blocking. Once we have real users, deferring this becomes painful — likely the first thing added post-MVP. Will require Resend integration and an in-app notification model.
- **Score weighting.** Some frameworks weight skills (must-haves vs nice-to-haves) in aggregates. MVP treats every skill equally. Adding weights later means adding a `weight` column to `expected_scores` and updating the aggregation logic on dashboards.
- **360 / peer reviews.** A different data model (peer assignments, anonymity, aggregation across multiple reviewers). Significant feature, separate roadmap item.
- **Goal setting and development plans.** The natural next product — gaps surfaced in reviews feed into development plans with milestones and tracking. Big enough to be its own product surface.
- **Auto-generation of next review cycle.** Cadences could spawn future cycles automatically. Deferred until we see real cadence usage.
- **Multiple scoring scales per company.** All scoring is on one company-wide scale in MVP. Some companies may want different scales per department or per skill type.
- **Custom review questions** beyond skill scoring + notes (e.g. free-text reflections, manager summary).
- **Bulk export** of reviews / framework / insights to PDF or Excel.
- **HRIS / ATS integrations.** Customer-driven — wait for real demand.
- **Full audit log table.** `created_at` / `updated_at` plus `employee_history` covers the highest-stakes audit needs in MVP.
- **SSO beyond Google + Microsoft** (Okta, SAML, etc.). Add when enterprise customers ask.
- **Per-department ordering of categories and skills.** Global ordering only in MVP. Easy to add later: one extra `position` column on `department_skills` and possibly a `department_category_order` table.
- **"Locked" skill expectations (Option B sharing).** If a company wants Communication-at-Senior to mean the same thing in every department, that needs an `is_locked` flag on `expected_scores` or a parallel "shared expectations" model. Deferred until requested.
