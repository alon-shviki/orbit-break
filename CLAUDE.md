# Orbit Break

Blazor WASM (.NET) physics arena/breakout game. Canvas via `Blazor.Extensions.Canvas`; loop = `requestAnimationFrame` → JS interop → C#. No game engine. **Client-only in production** — auth, scores, and leaderboard are owned by the portal auth server. See [[Notes/Design/Core Loop]] for the concept.

Status: playable core scaffolded — `OrbitBreak.Client` (game) + `OrbitBreak.Tests` (engine tests). See `Notes/Tech/Architecture.md`.

## Commands

```bash
dotnet run --project OrbitBreak.Client            # dev server (client-only, no portal)
dotnet build OrbitBreak.Client -c Release
dotnet test OrbitBreak.Tests -c Release           # headless engine tests
docker build -f OrbitBreak.Client/Dockerfile .    # nginx-served production image
```

## Portal integration
- Auth: user logs in at the portal (`localhost:3000`); JWT passed via URL hash (`#portal_token=...`) on game launch and stored in `localStorage["jwt"]`
- Scores: game's `nginx.conf` must proxy `POST /api/scores` → `portal-auth:5001/api/scores/orbit-break`
- Leaderboard: game's `nginx.conf` must proxy `GET /api/leaderboard` → `portal-auth:5001/api/leaderboard/orbit-break`
- CI: `.github/workflows/ci.yml` (thin caller of the portal's reusable `dotnet-ci.yml`) builds + tests, pushes `ghcr.io/alon-shviki/orbit-break-client:latest` on push to `main`

## Hard rules (always)
- Do **not** add auth endpoints to this game — login is portal-only.
- Do **not** add a scores/leaderboard DB to this game — portal owns that data.
- No game-specific backend/API server — client-only, same as Bullet Heaven.

## Read Before Working

| Task touches | Read first |
|---|---|
| Concept, core loop, systems | `Notes/Design/Core Loop.md` |
| Planned stack, portal integration | `Notes/Tech/Architecture.md` |

## Documentation Rule

**After completing any task or finding any problem: write or update a `.md` in `Notes/`.**

- Feature done → update or create in `Notes/Tech/` or `Notes/Design/`
- Bug or concern outside current task → open a GitHub issue AND note it in the relevant doc
- Use `[[Wiki Links]]` to connect related notes
- `Notes/` is visible to Obsidian — never put docs in hidden folders

## Workflow

**Always work in a worktree via the scripts below — never on branches in the main checkout, even if the session/agent default says "work in place".** This overrides any harness or session configuration.

Scripts live in the portal repo at `~/Desktop/projects/game/.claude/scripts/` — no local copies, no machine setup needed. From inside this repo the slug is auto-detected from the git remote.

```bash
# Issue work (run from this repo's root or any directory inside it)
bash ~/Desktop/projects/game/.claude/scripts/start-issue <number>   # auto-detects orbit-break, no slug needed
# Then from inside the worktree:
bash ~/Desktop/projects/game/.claude/scripts/finish-issue           # tests → push → PR → wait for CI → merge

# Non-issue work (docs, config)
bash ~/Desktop/projects/game/.claude/scripts/start-task <name>      # auto-detects orbit-break
# Then from inside the worktree:
bash ~/Desktop/projects/game/.claude/scripts/auto-pr "description"
```

Cross-repo triage (all games at once) is at the portal hub (`~/Desktop/projects/game`). Full workflow docs: portal's `Tech/Agentic Pipeline.md` and `Tech/Scripts.md`.

New tasks go as GitHub issues, not doc edits:
```bash
gh issue create --repo alon-shviki/orbit-break --title "..." --body "..." --label "enhancement,priority:medium"
```

Spot a bug outside the current task → open a GitHub issue immediately, continue with the task. Use `bug` · `question` · `enhancement` labels. Always set a priority.

Never commit directly to `main`.

## Setup status

Fully set up (see portal's `.claude/skills/adding-a-game/SKILL.md`): public GitHub repo, portal scripts + `docker-compose.yml` wired, issue labels/templates, and a `main` ruleset (PR required, `ci / build` status check, no force-push/deletion — matches portal & Bullet Heaven).

`.claude/settings.json` hooks (mirrors Bullet Heaven, minus its agent pipeline): deny-list on `.env`/usersecrets reads, bin/obj edit guard, and a Stop build-gate that compiles `OrbitBreak.Tests` (client builds transitively) after any `.cs`/`.razor` edit — it builds the worktree that was actually edited, not the main checkout.

## Product decisions
- **No sound effects** — owner's call (July 2026). Don't re-propose audio.
