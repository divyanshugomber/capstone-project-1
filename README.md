# capstone-project-1
this is yoga classes booking app/website where a user can come and book their session if they want mats or anythig that is also avalable
tech stack -React 18 with TypeScript — the UI framework; all components live in src/components/
Vite 7 — the build tool and dev server (vite.config.ts)
Tailwind CSS 3 — all styling, with a custom sage color palette and font setup in tailwind.config.js; dark mode runs through Tailwind's class strategy
lucide-react — all icons (moon/sun toggle, logos, form icons)
Google Fonts — Fraunces (serif headlines) and Inter (body text), loaded in index.html
Backend & data

Bolt Database (Postgres database) — stores the class schedule (yoga_classes) and customer bookings (bookings), with row-level security policies so the open, no-login setup stays safe
@supabase/supabase-js — the client library that talks to the database from the browser (src/lib/supabase.ts), using project environment variables for the URL and public key
Quality tooling

TypeScript strict checking — run via the typecheck script
ESLint 9 with React and TypeScript plugins — code linting
Custom touches: a scroll-reveal animation hook (src/hooks/useReveal.ts), a persisted light/dark theme hook (src/hooks/useTheme.ts), and stock photography served from Pexels
authorised owner - divyanshu
