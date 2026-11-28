# Made with AI Threads Assistant — static site files

Drafted 28 Nov 2026 for the Meta app "Made with AI Threads Assistant" (Threads API use case), per Grok's runbook (`~/workspace/user/files/muse-meta-runbook_1_lyb0.md`, §1, §4 B1–B3, §5).

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: names the app, one-paragraph description, links to the policy pages. |
| `privacy.html` | Privacy Policy URL for the app (App settings → Basic). |
| `terms.html` | Terms of Service URL for the app (required before Live mode). |
| `data-deletion.html` | Data deletion instructions page — used as both the Deauthorize callback URL and the Data deletion requests URL (runbook §4 B3). |
| `callback.html` | OAuth redirect page: reads the `code` query parameter and displays it on screen for pasting into the app. Set as the Valid OAuth redirect URI. |

## ⚠️ Contact email placeholder

Every email address in these files is the literal placeholder **`madewithai.co@proton.me`** (including inside `mailto:` links). The Made with AI mailbox does not exist yet. Once it is created (runbook §4 B1), find-replace `madewithai.co@proton.me` with the real address before uploading — it appears in `index.html`, `privacy.html`, `terms.html` and `data-deletion.html` (7 occurrences, including `mailto:` links). `callback.html` contains no email address.

## ⚠️ App icon still needed

`app-icon-1024.png` is **not** in this folder yet — it is to be generated separately. Requirements (runbook §4 B3): PNG, 1024 × 1024 px (Meta accepts 512–1024 px), under 5 MB, brand-only ("Made with AI"), no personal name or imagery. The app cannot be published without it.

## Content rules applied

- Public brand is only "Made with AI"; location wording is "Made with AI (operated in Australia)".
- No personal name, no personal address, no mention of Avenmere anywhere.
- No external assets, no cookies, no tracking scripts. `callback.html` uses one small inline script only and makes no external calls.

## Next steps (not done here)

1. Create the mailbox, then find-replace the placeholder above.
2. Generate `app-icon-1024.png` and add it to this folder.
3. Host on GitHub Pages under the `madewithai-co` account, repo `madewithai-site`, files at the root (runbook §4 B2). Expected base URL: `https://madewithai-co.github.io/madewithai-site/`
4. Enter the URLs in the Meta app dashboard (runbook §4 B3) and verify each page loads in a private window showing only "Made with AI" and the mailbox address.
