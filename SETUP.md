# Installation

Copy README.md, assets/, and .github/workflows/contribution-snake.yml into the root of the public profile repository `swan556/swan556`. Preserve hidden directories. Review changes before pushing.

The terminal banner and typing animation need no setup. The contribution snake uses GitHub Actions: after pushing, run **Actions → Update contribution snake → Run workflow** on the default branch if the push trigger hasn't already run. The initial placeholder is replaced with real contribution animations; the scheduled job refreshes them daily. No custom PAT is required, but the repository must allow GitHub Actions and the workflow's requested contents-write permission. Branch protection can prevent the bot from pushing; remove the optional snake section if you prefer not to allow this workflow.

Stats, typing, and badges are external services and may be rate limited, delayed, or unavailable. The original profile handles are preserved; public stats are not manually fabricated. The project links were based on the pinned repositories and public portfolio URL on the GitHub profile.
