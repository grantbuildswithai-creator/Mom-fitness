# HANDOFF — Susan's Stars

**Last Updated:** 2026-12-26 · Antigravity (Windows workstation)

## Current State

- **V1 is complete and frozen** through the end of the 56-day program (January 4, 2027). All 58 videos (56 + 2 spares) are wired in `index.html`; no application code changes were made in this session (docs-only: added `HANDOFF.md` and `CLAUDE.md` pointing to `AGENTS.md`).
- **Repository size note:** `unlockables/` plus root-level MP4s total ~438 MB (~44% of GitHub Pages' 1 GB soft limit), making off-Git video hosting a priority for V2.
- **V2 early planning (target launch: April)** — key ideas captured so far, with a goal of **minimal ongoing maintenance**:
  - **Evergreen / no end date:** Ongoing tracker with lifetime milestones and special bigger milestone videos/celebrations (no fixed expiration date requiring a V3 rebuild).
  - **Thought of the Day:** Shift daily quotes to a large curated pool of warm **Stoic & Buddhist** quotes (Mom's favorites; aiming for 365–500+ authentic, non-repeating entries).
  - **Zero-laptop video uploads via GCP (Cloud Storage + Cloud Run):**
    - Store media + `videos.json` manifest in a GCS bucket (public read, CORS enabled, byte-range streaming for iPhone Safari).
    - Tiny Cloud Run endpoint (`POST /upload` multipart: `file`, `from`, optional `id`/`n`, `Authorization: Bearer <token>`), **idempotent** by `id`, returning the exact manifest entry + public URL for verification.
    - **Confirmed with Muse:** Muse runs on Linux with internet access and can `curl` POST edited MP4s straight from WhatsApp to Cloud Run (token entered once via Muse's secure entry card). No laptop or GitHub web UI needed.
    - Optional: same Cloud Run service can host a simple PIN-protected mobile upload page for unedited phone clips, and support **bonus media types** (photos with captions / audio notes) alongside videos.
    - **Graceful "caught up" state:** When all queued videos are unlocked, show a warm fallback (e.g., rewatch a random family favorite) until new media arrives.
  - **Progress backup (exploring):** Keep zero-login `localStorage` on her iPhone as primary, paired with a silent ~2 KB `progress.json` backup in the same GCS bucket so stars/streaks survive a phone upgrade (and optionally let Muse/Grant see remaining video queue depth).
- **Git status:** Local commit only (paused before pushing to `main` because `main` auto-deploys GitHub Pages).

## Session Log

| Date | Summary |
| :--- | :--- |
| 2026-12-26 | Cloned repo locally under `grantbuildswithai-creator`; added `CLAUDE.md` and `HANDOFF.md`; confirmed V1 is frozen through Jan 4; brainstormed low-maintenance V2 design (April launch, evergreen milestones, Stoic/Buddhist quotes, bonus media types, silent GCS progress backup) and verified with Muse that a GCP Cloud Run + GCS upload endpoint closes the WhatsApp-to-site loop. |

## Next Steps

1. Decide on open V2 scope questions: updated daily blocks/PT routine (if any), same URL vs. fresh V2 URL, and whether V1 videos stay accessible in V2.
2. Write a concise V2 design spec (`DESIGN-V2.md` or updated `DESIGN.md`) once scope is settled.
3. Build and test the GCP Cloud Storage bucket + Cloud Run upload service (idempotent `POST /upload`, `videos.json` manifest, optional mobile upload page + `progress.json` backup) and connect Muse via its secure credential entry card.
4. Curate the Stoic & Buddhist quote pool for V2's Thought of the Day.
5. Build and test V2 frontend ahead of the April launch.
