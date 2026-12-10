# Contributing to Klix

Thanks for contributing to the Klix SDK. Changes should keep the public TypeScript API aligned with the Klix OpenAPI schema and preserve the NestJS adapter.

## Bug reports

Include the package version, Node.js version, operating system, a minimal reproduction, expected and actual behavior, and a redacted request or response shape when relevant. Never include API keys, signatures, or customer data.

## Pull requests

- Explain the user-facing change and affected API surface.
- Add or update tests in `test/` for new behavior.
- Update the README and changelog for public API changes.
- Keep generated schema changes limited to the corresponding OpenAPI update.
- Run `npm test`, `npm run typecheck`, and `npm run build` before opening the pull request.

## Code style

- Use TypeScript with two-space indentation and the existing formatting conventions.
- Keep resource methods and NestJS exports typed and consistent.
- Do not commit credentials, generated build output, or unrelated formatting changes.
