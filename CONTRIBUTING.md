# Contributing to ARA 2794 · Habitat Guardian · Turtles

Thank you for helping protect turtle habitats. This project is **local-first** and **trilingual (EN/PT/ES)**.

## Principles
- **Local-first:** records, exports and settings stay on the user's device; no feature may require an account or send habitat data to a server by default.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Habitat safety:** never commit exact nest locations, sensitive coordinates or photos that reveal them. Use generalised areas in examples.
- **Evidence over claims:** restoration guidance should state what to observe and how to verify change across seasons.

## Making a change
1. Edit `index.html` or the docs (`docs/guide.md`, `examples/scenarios.md`).
2. Keep the three languages in parity.
3. Run the tests:

```bash
node tests/run.mjs
```

4. Open a pull request describing the habitat problem, the change and how you verified it.

## Content guidelines
Prefer native species, dark-sky lighting, hand clean-ups and permit-based work with local groups. Do not recommend moving eggs or hatchlings, handling nesting females, or raking beaches.
