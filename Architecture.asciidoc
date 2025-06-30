= Architecture

This section describes the overall architecture, folder structure, and major components of GuildBoard.

== Tech Stack

Framework:: Angular 17 (Standalone Components)

Language:: TypeScript

Styling:: TailwindCSS

Backend:: NestJS + Supabase (separate repo)

Authentication:: Battle.net OAuth2

Data Sources:: Blizzard API, Raider.io API

CI/CD:: GitHub Actions, Vercel (frontend), Railway (backend)

== Folder Layout

[source]

src/
├── app/                  # root of application code
│   ├── core/             # singleton services, models, interceptors
│   ├── shared/           # reusable components, directives, pipes
│   ├── features/         # feature modules
│   │   ├── auth/         # login flow & Battle.net OAuth
│   │   ├── dashboard/    # main dashboard layout & routes
│   │   └── guild-overview/ # guild info & member list components
│   └── environments/     # environment.ts, environment.prod.ts
├── assets/               # images, icons, static files
├── styles/               # Tailwind config, global styles
└── index.html            # entry HTML file

== Data Flow

User Login::

Click “Login with Battle.net” → OAuth redirect → callback to /auth/callback → token exchange → session stored in Supabase.

Guild Data Fetch::

Frontend calls /api/guild → NestJS backend retrieves data from Blizzard API & Raider.io → caches in Supabase → returns JSON.

Rendering::

Angular services subscribe to observables → components update UI with raid progress & member stats.

== Component Breakdown

AuthModule:: handles OAuth redirect, token storage, session management.

DashboardModule:: top-level layout; includes HeaderComponent, SidebarComponent, RouterOutlet.

GuildOverviewComponent:: displays guild name, realm, faction.

MembersTableComponent:: paginated table with avatars, item levels, roles.

RaidProgressComponent:: segmented progress bars per difficulty.

MythicPlusComponent:: top runs list with affixes & dungeons.

== Backend Interaction

ApiService:: centralized HTTP client in core.

AuthInterceptor:: appends Bearer token to requests.

NotificationService & LoadingService:: handle errors and loading states globally.