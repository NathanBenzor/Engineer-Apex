# NestJS over Express for the backend

NestJS was chosen over Express (or plain Next.js API routes) because it provides first-class dependency injection, a module system, and a `@nestjs/cqrs` package that implements Command/Query buses as core primitives. This means CQRS is enforced by the framework rather than hand-rolled conventions. The module and DI system also mirrors .NET/C# patterns directly — the primary backend stack at Carvana — making the architecture immediately legible to engineers who work in that ecosystem.

## Considered Options

- **Express** — more familiar, less opinionated. Rejected because wiring DI and CQRS manually adds boilerplate without architectural benefit, and the result would be less recognizable to a .NET-oriented engineering team.
- **Next.js API routes** — would keep the monorepo simpler but blurs the frontend/backend boundary. CQRS handlers inside API routes obscure the architecture rather than expressing it.
