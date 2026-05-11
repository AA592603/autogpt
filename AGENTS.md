# AutoGPT Platform Contribution Guide

This guide provides context for coding agents when updating the **autogpt_platform** folder.

## Directory overview

- `autogpt_platform/backend` – FastAPI based backend service.
- `autogpt_platform/autogpt_libs` – Shared Python libraries.
- `autogpt_platform/frontend` – Next.js + Typescript frontend.
- `autogpt_platform/docker-compose.yml` – development stack.

See `docs/content/platform/getting-started.md` for setup instructions.

## Code style

- Format Python code with `poetry run format`.
- Format frontend code using `pnpm format`.

## Frontend guidelines:

See `/frontend/CONTRIBUTING.md` for complete patterns. Quick reference:

1. **Pages**: Create in `src/app/(platform)/feature-name/page.tsx`
   - Add `usePageName.ts` hook for logic
   - Put sub-components in local `components/` folder
2. **Components**: Structure as `ComponentName/ComponentName.tsx` + `useComponentName.ts` + `helpers.ts`
   - Use design system components from `src/components/` (atoms, molecules, organisms)
   - Never use `src/components/__legacy__/*`
3. **Data fetching**: Use generated API hooks from `@/app/api/__generated__/endpoints/`
   - Regenerate with `pnpm generate:api`
   - Pattern: `use{Method}{Version}{OperationName}`
4. **Styling**: Tailwind CSS only, use design tokens, Phosphor Icons only
5. **Testing**: Integration tests (Vitest + RTL + MSW) are the default (~90%, page-level). Playwright for E2E critical flows. Storybook for design system components. See `autogpt_platform/frontend/TESTING.md`
6. **Code conventions**: Function declarations (not arrow functions) for components/handlers

- Component props should be `interface Props { ... }` (not exported) unless the interface needs to be used outside the component
- Separate render logic from business logic (component.tsx + useComponent.ts + helpers.ts)
- Colocate state when possible and avoid creating large components, use sub-components ( local `/components` folder next to the parent component ) when sensible
- Avoid large hooks, abstract logic into `helpers.ts` files when sensible
- Use function declarations for components, arrow functions only for callbacks
- No barrel files or `index.ts` re-exports
- Avoid comments at all times unless the code is very complex
- Do not use `useCallback` or `useMemo` unless asked to optimise a given function
- Do not type hook returns, let Typescript infer as much as possible
- Never type with `any`, if not types available use `unknown`

## Testing

- Backend: `poetry run test` (runs pytest with a docker based postgres + prisma).
- Frontend integration tests: `pnpm test:unit` (Vitest + RTL + MSW, primary testing approach).
- Frontend E2E tests: `pnpm test` or `pnpm test-ui` for Playwright tests.
- See `autogpt_platform/frontend/TESTING.md` for the full testing strategy.

Always run the relevant linters and tests before committing.
Use conventional commit messages for all commits (e.g. `feat(backend): add API`).
Types: - feat - fix - refactor - ci - dx (developer experience)
Scopes: - platform - platform/library - platform/marketplace - backend - backend/executor - frontend - frontend/library - frontend/marketplace - blocks

## Pull requests

- Use the template in `.github/PULL_REQUEST_TEMPLATE.md`.
- Rely on the pre-commit checks for linting and formatting
- Fill out the **Changes** section and the checklist.
- Use conventional commit titles with a scope (e.g. `feat(frontend): add feature`).
- Keep out-of-scope changes under 20% of the PR.
- Ensure PR descriptions are complete.
- For changes touching `data/*.py`, validate user ID checks or explain why not needed.
- If adding protected frontend routes, update `frontend/lib/supabase/middleware.ts`.
- Use the linear ticket branch structure if given codex/open-1668-resume-dropped-runs

## Cursor Cloud specific instructions

### Infrastructure services (Docker)

Before running backend or frontend, start the Docker infrastructure from `autogpt_platform/`:

```bash
sudo dockerd &>/tmp/dockerd.log &  # if not already running
sudo docker compose up -d db kong auth redis-0 redis-1 redis-2 redis-init rabbitmq falkordb
```

Core services: PostgreSQL (port 5432), Supabase Auth (via Kong on port 8000), Redis Cluster (ports 17000-17002), RabbitMQ (port 5672). FalkorDB (port 6380) is optional (Graphiti memory, behind feature flag).

### Database migrations

After Docker infra is healthy, run from `autogpt_platform/backend`:

```bash
poetry run prisma migrate deploy
poetry run prisma generate
poetry run gen-prisma-stub
```

### Running the backend

From `autogpt_platform/backend`: `poetry run app` starts all backend microservices (REST on 8006, WS on 8001, executor, scheduler, notification, database manager, copilot executor). Uses `ENABLE_EMAIL_AUTOCONFIRM=false` in the Docker GoTrue config, but the compose file overrides it with `GOTRUE_MAILER_AUTOCONFIRM: true` so signups are auto-confirmed locally.

### Running the frontend

The `pnpm dev` script in `autogpt_platform/frontend` runs `generate:api:force` first, which tries to fetch the OpenAPI spec from the live backend. If the backend is not yet serving, run `pnpm generate:api` (uses local spec) separately first, then start the dev server with `npx next dev --turbo`.

### Frontend API generation

The frontend depends on generated API client files in `src/app/api/__generated__/`. Without these, `pnpm types` will fail. Generate with `pnpm generate:api` (from local spec) or `pnpm generate:api:force` (fetches from running backend).

### Gotchas

- Docker-in-Docker requires `fuse-overlayfs` storage driver and `iptables-legacy` (already configured in the VM snapshot).
- Poetry must be on PATH: `export PATH="$HOME/.local/bin:$PATH"`.
- The `make init-env` target copies `.env.default` to `.env` for platform root, backend, and frontend; it is safe to re-run (uses `cp -n`).
- Backend block tests: ~11 blocks fail in CI/locally due to missing fixtures or dependency issues (pre-existing, not environment-related). 986+ blocks pass.
- Frontend tests: all 178 test files pass with `pnpm test:unit`.
