# B2D legal pages

This folder contains static pages intended for a separate public GitHub Pages repository.

## Before publishing

1. In `privacy-policy.html`, replace:
   - `[INSERT YOUR LEGAL NAME OR BUSINESS NAME]`
   - `[INSERT A MONITORED SUPPORT/PRIVACY EMAIL]`
2. Make the same replacements in `data-deletion.html`.
3. Confirm the descriptions of data collection, providers, retention and deletion match the actual production implementation.
4. Do not publish until the contact email is real and monitored.

## Publish with GitHub Pages

1. Create a public repository named `b2d-legal`.
2. Upload `privacy-policy.html`, `data-deletion.html`, and optionally this README to the repository root.
3. In repository Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish.

Expected page URLs:
- `https://YOUR_GITHUB_USERNAME.github.io/b2d-legal/privacy-policy.html`
- `https://YOUR_GITHUB_USERNAME.github.io/b2d-legal/data-deletion.html`

These URLs become usable only after GitHub Pages successfully publishes the repository.

## Important

These are practical starter templates, not legal advice or a guarantee of Meta approval. Review them against your real production data flows and applicable legal requirements before publishing.
