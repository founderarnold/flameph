# FLAME PH Permanent Non-Destructive Development Rules

These instructions apply to the entire repository. More specific `AGENTS.md` files may add project-specific guidance, but they must not weaken or contradict these permanent rules.

## Protect the Existing System

- Preserve all existing application source code, website pages, functionality, behavior, integrations, and user flows unless the repository owner explicitly authorizes a specific change.
- Do not modify the Supabase database, including its schema, migrations, policies, functions, triggers, storage, authentication configuration, or production data.
- Do not modify Vercel configuration, project settings, environment variables, domains, build settings, or deployment settings.
- Do not install, remove, or upgrade dependencies, and do not regenerate dependency lockfiles.
- Do not create or migrate the work into a new repository.

## Safe Git and Release Workflow

- Perform proposed work on a separate feature branch and submit it through a pull request for owner review.
- Do not merge pull requests or merge changes into a protected or production branch.
- Do not deploy to production or trigger a production deployment.
- Before finishing, verify the diff and report every file created or modified. Explicitly confirm whether application files remained unchanged.

## Conflict Handling

- Treat any instruction that would require a prohibited action above as blocked.
- Stop and request explicit owner direction when a requested task cannot be completed without changing protected application code, pages, functionality, Supabase, Vercel, dependencies, repository structure, merge state, or production deployment.
