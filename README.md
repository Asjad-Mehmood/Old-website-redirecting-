# exceltokml.com: moved to surveyxdigital.com

The old address of the website. It has no pages of its own: Vercel serves only `vercel.json`.

**Every page is moved permanently (301)** to the same page on the new site:
exceltokml.com/download → www.surveyxdigital.com/download, with its query string. A 301 is how
Google moves a page's ranking to its new address (with Search Console's Change of address);
downloads keep working too (exceltokml.com/roadpro/RoadPro.zip gives the zip). The earlier "we've
moved" page was noindex with every page pointing at the new home page, so Google dropped the old
pages instead of moving them.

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
4. Check: `https://www.exceltokml.com/download` → 301 to `https://www.surveyxdigital.com/download`;
   `https://www.exceltokml.com/api/latest-release` → JSON (200), not a redirect.

5. Google Search Console: on the exceltokml.com property, Settings → Change of address →
   surveyxdigital.com.

Keep the domain renewed for years: old links, old installs and search results point here.

© 2026 SurveyX Digital. All rights reserved.
