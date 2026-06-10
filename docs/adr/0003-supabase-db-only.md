# Supabase used as hosted PostgreSQL only

Supabase provides a free hosted PostgreSQL instance and is used exclusively for that — the connection string is taken and all other Supabase services (Auth, Realtime, Storage) are deliberately ignored. Auth is owned by NestJS + Passport (GitHub OAuth + JWT). Real-time push is owned by the NestJS WebSocket gateway. Letting Supabase own these concerns would replace the most architecturally significant parts of the application with managed services, hollowing out the CQRS and event-driven design.

## Considered Options

- **Supabase Auth + Realtime** — would reduce boilerplate but obscures the architecture. The goal of this project is to demonstrate how these systems are built, not to demonstrate the ability to configure a third-party service.
- **Local Docker Postgres only** — viable for local development but provides no shareable live URL for reviewers. Supabase's free tier solves hosting without adding dependency.
