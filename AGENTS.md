# FonFon Repository Guidance

## Product

- Stage 1: matching experience embedded in a wedding invitation.
- Stage 2: expand into a monetized dating/mating app only after Stage 1 validation.
- Preserve decisions, changes, implementation status, and validation results.

## Data boundary

- Never mix personal acquaintance records with FonFon service-user data.
- Do not commit real personal profiles, birth data, credentials, secrets, or production user data.
- Use synthetic fixtures for development and tests.

## Engineering

- Prefer a small validated end-to-end flow over speculative feature expansion.
- Run relevant tests/builds after changes and report actual results.
- Surface conflicts with existing product decisions as proposals instead of silently overwriting them.

