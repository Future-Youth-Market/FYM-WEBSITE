# Future Youth Market website

Future Youth Market (FYM) is a student-led organization where students work together on projects they can share. This repository contains the standalone FYM V1 website prepared for Netlify. The existing Wix site is not changed by this build or deployment configuration.

## Run locally

Requires Node.js 20 or newer. No Wix tooling or environment variables are needed to build the public site.

```sh
npm ci
npm run dev
```

Open `http://127.0.0.1:4177/`. The preview serves the generated `dist/` directory. Run `npm run build` to rebuild after editing content; restart `npm run dev` to preview the new build. Run `npm test` for route and content checks.

## Structure

- `fym-site-copy/`: approved standalone HTML/CSS/JS design, local project imagery, and Decap `/admin/` files.
- `content/projects/*.json`: project content. Active and completed projects get `/projects/<slug>/` pages from one template; coming-soon projects appear only in the marketplace.
- `content/team.json`: verified team members, in display order.
- `scripts/build-site.cjs`: zero-dependency static build into `dist/`.
- `scripts/dev-site.cjs`: local static preview of that build.
- `scripts/test-site.cjs`: direct-route and launch-content checks.
- `src/`, `wix.config.json`, and `scripts/build-wix-embed.cjs`: legacy Wix/Velo integration, preserved for reference but excluded from the Netlify build.

The build copies existing pages, replaces the Home featured project, Projects marketplace, Team feature, and reusable project detail from the JSON content, then writes standalone HTML. It does not use Velo or a Wix embed. Historical Kelly Angelovic and TravelerLenz case studies remain separate from the current-project marketplace.

## Netlify

Connect the existing GitHub repository `Future-Youth-Market/FYM-WEBSITE` to a **new Netlify preview project**, not the current Wix production site. `netlify.toml` runs `npm run build` and publishes `dist/`. Each public route has its own `index.html`; direct visits and refreshes do not need an SPA fallback. Keep Wix and DNS untouched until FYM approves the replacement.

Set the optional build-time variable `SCHOLARSHIP_FINDER_URL` on the **main FYM website** in Netlify once the separately deployed Finder has an approved public HTTPS URL. Rebuild the main site to activate **Explore Scholarship Finder** on the Projects card and the existing project detail page. With the variable unset or blank, both pages show **Scholarship Finder coming soon**. Invalid destinations fail the build. The separate **Apply to Join Project** links still open the recruitment form.

The live Finder has now been approved and deployed. `netlify.toml` configures
`SCHOLARSHIP_FINDER_URL = "https://fym-scholarshipfinder.netlify.app/"` for the
main site's Netlify build. Remove any stale site-level override that points to
an old destination. This activates the existing button on `/projects/` and
`/projects/scholarship-opportunity-finder/`, opening the separate application in
a new tab. It does not import Finder code/data or replace the FYM site.

For a local production-equivalent preview in PowerShell:

```powershell
$env:SCHOLARSHIP_FINDER_URL = 'https://fym-scholarshipfinder.netlify.app/'
npm run dev
```

This repository's standalone Netlify build does not update an older Wix site.
Verify the main website's actual hosting arrangement before claiming a live
integration or changing any production domain/DNS.

For an approved launch, verify the destination independently and check both FYM links in a preview build before releasing the integration. A return link from the Finder to FYM is a separate follow-up for the Finder repository.

Idea submissions currently open the existing FYM Wix Form as an external service; replacing that form later requires an FYM-owned form URL, not a site rebuild.

## Content manager

Decap CMS is at `/admin/`. Its GitHub backend edits `content/projects/*.json` and `content/team.json`, then commits to `main`; Netlify rebuilds when that branch changes. FYM's Netlify owner must configure GitHub OAuth before anyone can log in. No token or client secret belongs in this repository. See [the non-developer CMS guide](docs/FYM-CMS-GUIDE.md) and [developer handoff](docs/DEVELOPER-HANDOFF.md).

The supported setup is [Decap's GitHub backend](https://decapcms.org/docs/github-backend/) with [Netlify's OAuth provider](https://docs.netlify.com/manage/security/secure-access-to-sites/oauth-provider-tokens/). Netlify's Git Gateway is deprecated for new configurations, so this project does not use it.

FYM should retain administrative access to GitHub, Netlify, the domain/DNS account, Decap OAuth configuration, Google Forms, and response Sheets. Two appropriate FYM leaders should have admin access where possible. Do not put passwords or tokens in project files.
