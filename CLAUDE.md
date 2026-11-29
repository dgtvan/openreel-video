# Repo rules

This is a fork/mirror of `Augani/openreel-video`.

## The desktop build is disabled — do not re-enable it

Disabled 2026-11-29 by the repo owner. **Temporary**, but only the owner lifts it.

A packaged desktop build embeds an `electron-updater` feed pointing at
`https://dl.openreel.video` (upstream's server). It checks that feed on launch and
installs what it downloads on quit. This fork must not produce such a build, so every
path that packages or publishes the desktop app is switched off:

| Where | How it is off |
| --- | --- |
| `.github/workflows/release.yml` | real triggers commented out; `on: workflow_dispatch:` only; every job `if: false` |
| `.github/workflows/desktop-readiness.yml` | same (it compiles the desktop app and downloads ffmpeg binaries on a schedule) |
| `apps/desktop/electron-builder.yml` | the `publish:` block is commented out |
| `apps/desktop/package.json` | `pack` and `dist` exit 1; the originals are kept as `pack:disabled-original` / `dist:disabled-original` |

**Do not undo any of that** — not as a drive-by cleanup, not to make CI pass, not
because a workflow "looks broken", not as a side effect of another task. Do not add a
new script, workflow or command that runs `electron-builder`. If something you are asked
to do seems to need the desktop build, stop and ask the owner first.

Unaffected and fine to use: the web app (`pnpm dev`, `pnpm build`), the desktop app in
development (`pnpm --filter @openreel/desktop dev`), typechecks and tests.

## Astryx is reference-only

`@astryxdesign/cli` (root devDependency) and `ASTRYX.md` are kept on purpose: the CLI is
useful for agent-assisted UI work (`pnpm exec astryx component <Name>`, `astryx template`,
`astryx docs tokens`).

But **this project's design system is `packages/ui`** — Radix UI + Tailwind +
`class-variance-authority` + lucide + motion. `@astryxdesign/core` is *not* installed and
its stylesheets are not imported, so treat Astryx output as reference material only:
read it for structure, props and token names, then build with `packages/ui`. Do not
`import` from `@astryxdesign/*` and do not add it as a dependency without being asked.

## Personal fork

Upstream links are left as they are (`package.json` `repository`/`bugs`,
`.github/FUNDING.yml` → `Augani`). Do not repoint them at this fork without being asked.
