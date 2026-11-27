# exceltokml.com: moved to surveyxdigital.com

The old address of the website. It has no pages of its own: Vercel serves only `vercel.json`
(and `index.html` / `moved.html`, the "we've moved" page, as a fallback).

**Every page** shows the "we've moved" page (`moved.html`) for a few seconds, then goes on to the
same page on the new site (exceltokml.com/download → www.surveyxdigital.com/download), with
`?from=exceltokml` so the new site shows a short note too. Each page names its new address as its
canonical, so search engines move the page to it.

**What the installed programs use is passed through, not redirected** (Vercel rewrites to
www.surveyxdigital.com), because programs already installed still talk to www.exceltokml.com:

| Path | Who uses it |
|---|---|
| `/api/*` | every program: sign-in, saving, the Toolkit's tool list and updates |
| `/traverse/app` | the Traverse & Level Windows program (its window keeps its data on this address) |
| `/slope-calculation/app`, `/app` | web apps installed on phones and computers from this address |
| `/_next/*`, `/assets/*`, `/toolkit-selects.js` | what those pages load |

Never redirect these: a program would lose its sign-in, its saved work or its updates.

## Set up (once)
1. Vercel → Add New → Project → import this repository. Framework preset: **Other**, no build
   command, output directory: the repository root.
2. In the **old** website project, remove the domains `exceltokml.com` and `www.exceltokml.com`
   (only after the main website answers on www.surveyxdigital.com).
3. In this project, add `exceltokml.com` and `www.exceltokml.com`.
4. Check: `https://www.exceltokml.com/download` shows the "we've moved" page, then opens
   `https://www.surveyxdigital.com/download`;
   `https://www.exceltokml.com/api/latest-release` → JSON (200), not a redirect.

Keep the domain renewed for years: old links, old installs and search results point here.

© 2026 SurveyX Digital. All rights reserved.
