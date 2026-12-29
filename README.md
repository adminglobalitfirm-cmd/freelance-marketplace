# কাজখুঁজি — Freelance marketplace MVP

A Bengali-language static MVP for browsing sample freelance listings and posting a listing locally in the current browser.

## Demo behavior

- Search sample listings and filter by category.
- Create a listing stored in the browser's `localStorage` only.
- Sample jobs are explicitly marked as samples; they are not real offers and have no application/contact flow.
- Posts are not shared with other visitors. There is no authentication, backend, payment processing, or revenue guarantee.

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml` and deploys this static site to GitHub Pages. The workflow enables Pages for the repository. The public URL is shown in the workflow's `github-pages` deployment environment when deployment completes.

A real public marketplace requires a backend, account and moderation flows, privacy/security review, and a real application/contact channel. Payment or monetization features require separate provider and legal setup.
