# Tests co-located with source files

Unit tests live next to the file they test (`vehicle.entity.spec.ts` beside `vehicle.entity.ts`) rather than in a separate top-level `tests/` or `__tests__/` directory. Integration tests use a distinct suffix (`*.integration-spec.ts`) to allow separate test runs. Co-location was chosen because it makes the relationship between a module and its tests unambiguous, reduces the friction of writing tests alongside new code, and matches the convention used by both the NestJS and Next.js ecosystems out of the box.
