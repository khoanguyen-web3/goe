# GOE Alliance

Static landing page for the GOE Alliance (Global On-chain Economy Alliance).

`v2_build.py` regenerates the HTML (`index.html`, `ledger.html`, `blog.html`, `article.html`, `about.html`, `activities.html`, and the posts under `blog/`) from `blog_posts.json` and the assets in `img/`.

`about.html` and `activities.html` are intentionally disabled in the navigation (shown as coming soon, with no URL) and excluded from deploy for now.

## Analytics

Every public page, including `/newsletter/2026` and `/en/newsletter/2026`, loads Vercel Web Analytics from `/_vercel/insights/script.js`. The script uses no cookies and stores no personal identifiers. Page views and referrers appear in the Vercel dashboard for project `goe-ledger-site` after Web Analytics is enabled. UTM query parameters do not change page rendering.
