# AI-Assisted Development Notes

## Reflection

I used AI as a thinking partner throughout the design phase of this project — not as a code generator. Every architectural decision in this codebase was the result of a conversation where I pushed back, asked follow-up questions, and made the final call myself.

A few examples of where that distinction mattered:

**I overrode the AI's recommendation on the tech stack.** The initial suggestion was to build the backend in C#/.NET Core to mirror Carvana's stack directly. I chose TypeScript/NestJS instead — not because the AI was wrong, but because I knew I couldn't demonstrate genuine understanding of a language I've never written. The counter-recommendation was to use NestJS specifically because its DI and module system mirrors .NET patterns. That reasoning made sense to me, so I accepted it.

**I pushed the architecture further than the initial suggestion.** The first recommendation was a clean layered architecture (option A). I had experience with that pattern and wanted something more challenging. The grilling session helped me understand CQRS well enough to commit to it — but I had to ask what DI was, what the module system meant, and walk through every layer before I felt confident it was the right call.

**I asked questions until the structure made sense.** The full folder structure walkthrough — understanding why each file lives in each layer and what would break if it didn't — was my idea. I didn't accept "here's the structure" without understanding the reasoning behind every decision.

The ADRs in `docs/adr/` document the decisions that came out of this process. They represent real trade-offs I understood and chose between, not a list of whatever the AI suggested first.

---

## Factual Breakdown

### Architecture & Design Phase
- Used AI in a structured "grilling" session to pressure-test the architecture before writing a single line of code
- AI proposed the initial feature set (search, watchlist, price drop alerts, admin panel) — I confirmed it fit within scope
- AI recommended CQRS + NestJS — I asked for explanations of DI, module systems, and CQRS before agreeing
- AI produced the full folder structure and layer rationale — I requested a walkthrough of every piece before accepting it
- All five ADRs were written collaboratively — AI drafted based on decisions I made during the grilling session

### Decisions I made that differed from initial AI recommendations
| Topic | AI Initial Recommendation | My Decision | Reason |
|---|---|---|---|
| Backend language | C#/.NET Core | TypeScript/NestJS | No C# experience — can't demonstrate understanding I don't have |
| CQRS strictness | Separate read/write databases | Single Postgres with materialized view | Over-engineered for this scale |
| Supabase usage | Not specified | Connection string only, ignore Auth/Realtime | Preserving the architectural story |
| Domain | Vehicle search (standard) | Vehicle search + real-time price alerts | Wanted the architecture to be the differentiator, not the domain |

### Development Phase
> This section will be updated as the project is built out.

---

## On AI and learning

Building this project with AI assistance taught me something specific: AI is most useful when you already know enough to evaluate what it tells you. The architecture decisions in this project only landed well because I kept asking "why" until I understood the reasoning — not just the answer. That's the same skill that makes a developer useful in a code review.
