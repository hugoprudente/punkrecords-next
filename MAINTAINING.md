# Maintaining punkrecords (solo-friendly)

This repo is optimized for **one person** doing triage, planning, and releases without drowning in process.

## Weekly rhythm (adjust to your cadence)

1. **Issues:** Triage new items—apply labels, ask one clarifying question if needed, reproduce bugs or mark `triage`.
2. **Discussions:** Answer Q&A, react to Ideas, convert strong threads into issues with a link back.
3. **Close the loop:** Comment when you fix, defer, or won’t do something—short notes reduce repeat reports.

## Decision shortcuts

| Situation | Suggestion |
| --------- | ---------- |
| Vague bug report | Ask for steps + environment once; if no reply in ~2–4 weeks, close as incomplete (reopen anytime). |
| Huge feature in one issue | Split into smaller issues or a checklist in the body; ship in slices. |
| Idea with no clear owner | Keep in Discussions until there’s a problem statement + acceptance sketch. |
| Duplicate | Close with `Duplicate of #123` (GitHub links automatically). |

## GitHub settings worth enabling

- **Discussions** with **Ideas** and **Q&A** (trim unused categories).
- **Issue templates** (already in this repo under `.github/ISSUE_TEMPLATE/`).
- **Auto-delete head branches** after merge on the code repo (less clutter).
- **Default branch protection** on `main` for the codebase repository if you’re solo but want safety nets (required checks only—avoid heavy review rules if it’s just you).

## Automation and bots (optional, low overhead)

- **Dependabot** on the repository that builds the site for npm/GitHub Actions updates (grouped weekly reduces noise).
- **Issue templates + labels** (already set) so you can filter `label:bug` or `label:enhancement`.
- **Saved replies** (your profile → Saved replies) for “Thanks, need repro steps”, “Moved to discussion”, etc.
- **Milestones** only when you’re shipping dated work; otherwise use a simple **Roadmap** discussion or GitHub **Projects** with one “Now / Next / Later” board.

## Communication without burning out

- Pin **one** “Start here” discussion or README section; don’t maintain five docs that repeat the same thing.
- Use **releases** or a single **changelog** discussion for user-visible changes; link from the app or socials when you announce.
- Say **no** or **not now** explicitly—community members prefer closure over silence.

## If discussion templates don’t show

Category form files must be named after the **category slug**. In **Settings → Discussions → Categories**, open a category and check the URL slug, then rename `.github/DISCUSSION_TEMPLATE/*.yml` to match (e.g. `q-a.yml` vs `q-and-a` depending on your repo).

## Security and abuse

Add a **security policy** on the repositories you care about. For spam issues, use **Report content** and block as needed; keep public repos welcoming but low-drama.
