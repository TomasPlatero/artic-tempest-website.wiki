= Architecture

This section describes the overall architecture, folder structure, and major components of GuildBoard.

== Tech Stack

* **Framework**:: Angular 17 (Standalone Components)  
* **Language**:: TypeScript  
* **Styling**:: TailwindCSS  
* **Backend**:: NestJS + Supabase (separate repo)  
* **Authentication**:: Battle.net OAuth2  
* **Data Sources**:: Blizzard API, Raider.io API  
* **CI/CD**:: GitHub Actions, Vercel (frontend), Railway (backend)  

== Folder Layout

The frontend repository is structured as follows:

src/
├── app/
│ ├── core/ // Singleton services, models, interceptors
│ ├── shared/ // Reusable components, directives, pipes
│ ├── features/ // Feature modules (login, dashboard, guild)
│ │ ├── auth/ // Login flow & Battle.net OAuth
│ │ ├── dashboard/ // Main dashboard layout & routes
│ │ └── guild-overview/ // Guild info & member list components
│ └── environments/ // environment.ts, environment.prod.ts
├── assets/ // Images, icons, static files
├── styles/ // Tailwind config, global styles
└── index.html


== Data Flow

1. **User Login**  
   User clicks “Login with Battle.net” → redirected to Battle.net OAuth → callback to `/auth/callback` → token exchange → store session in Supabase.

2. **Guild Data Fetch**  
   Frontend calls `/api/guild` → NestJS backend retrieves data from Blizzard API and Raider.io → caches in Supabase → returns JSON.

3. **Rendering**  
   Angular services subscribe to data observables → components update UI with latest raid progress, member stats.

== Component Breakdown

* `AuthModule`:: handles OAuth redirect, token storage, session management.  
* `DashboardModule`:: top-level layout; includes `HeaderComponent`, `SidebarComponent`, `RouterOutlet`.  
* `GuildOverviewComponent`:: displays guild name, realm, faction.  
* `MembersTableComponent`:: paginated table with avatars, ilvl, roles.  
* `RaidProgressComponent`:: segmented progress bars for each difficulty.  
* `MythicPlusComponent`:: top runs list with affixes and dungeons.

== Interaction with Backend

* All HTTP calls are managed through a single `ApiService` in `core`.  
* Requests are intercepted by `AuthInterceptor` to append the Bearer token.  
* Errors and loading states are handled centrally via `NotificationService` and `LoadingService`.

---

Next up: **Development Guide** (branching, PR conventions, coding standards). Dime si quieres ese apartado listo.

