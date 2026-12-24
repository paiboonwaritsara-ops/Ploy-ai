PLOY AI v0.0.2 | PLY-02 Chat System
Base: v0.0.1a Image Recovery (embedded portrait retained).
Upload index.html to the root of the existing GitHub repository, replacing the previous version. Commit and redeploy via the existing Cloudflare Pages project if configured. No external dependencies or API calls.
Chat rooms and preferences use browser localStorage. Data is specific to origin/browser; previews may not persist it. Not encrypted, not synced, and not long-term AI memory. Do not enter sensitive data. Maximum 100 rooms, 500 messages (including simulated replies) per room. No migration of v0.0.1a temporary messages, as those were not saved.
Tested Chromium DOM using injected localStorage simulation because navigation to file/HTTP was blocked by environment policy. Real browser storage, Safari/iPad, Android and deployed site still require acceptance testing.
Commit: feat(ploy): add local chat rooms and collapsible portrait (PLY-02)
