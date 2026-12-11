# Plan: move Relicta from relicta.tech to klarlabs.de

- **Tracking issue:** relicta-tech/relicta#427 ("Migrate canonical Relicta endpoints to Klarlabs")
- **Decision (owner, 2026-12-09):** let `relicta.tech` lapse and move under Klarlabs. **D4 (owner, 2026-12-11): it will not be renewed. D9: it expires on 2026-12-15, as confirmed in Cloudflare Registrar.** Every date below uses Dec 15.
- **Plan written:** 2026-12-11 (four days before expiry). **Approved by the owner 2026-12-11** with decisions D1–D3 and D5–D8 as recommended (§8). D4 and D9 were decided by the owner later the same day (see above and §8).
- **Status 2026-12-11: phases A–C are done.**
  - **A (done):** the owner attached `relicta.klarlabs.de` (`relicta-site`) and `relicta-docs.klarlabs.de` (`relicta-docs`) as Pages custom domains. The Hetzner CNAMEs already existed with the right targets. Both hosts serve HTTPS.
  - **B (done):** relicta-tech/relicta-site#26 merged as `01ae928` and is live. Canonical URLs point to the new hosts, and missing pages return 404.
  - **C (done):** the owner deployed the two 301 Redirect Rules on the `relicta.tech` zone and checked that both keep the path and the query string.
  - **D (in progress), must finish before 2026-12-15:** private vulnerability reporting is enabled. relicta-tech/relicta#428 (SECURITY.md, MCP `WebsiteURL`, CHANGELOG upgrade notice) needs three things: #429 (dependency upgrades that clear the security scans; green), #430 (makes the path-scoped required checks report on every PR; without it #428 can never merge), and then #428 updated from `main`. The CLI release carrying the new URL ships after #428 merges, and its notes must include the upgrade notice (§7). The org-wide sweep found two more references, both now in PRs: the org profile (relicta-tech/.github#1) and a test fixture in relicta-hub (relicta-tech/relicta-hub#53).
  - **E (pending):** expiry on 2026-12-15.
- **Scope of this document:** the inventory, the target URLs, the manual cutover order, the smoke checks, rollback, and what can't be undone after expiry. The code changes are listed here but not made. They go in follow-up PRs once this plan is approved.

## 1. Recommendation

| Today | Target | Cloudflare Pages project |
|---|---|---|
| `https://relicta.tech` | `https://relicta.klarlabs.de` | `relicta-site` |
| `https://docs.relicta.tech` | `https://relicta-docs.klarlabs.de` | `relicta-docs` |

Use a separate host for the docs, not `relicta.klarlabs.de/docs`. Here is why:

| | `relicta-docs.klarlabs.de` (recommended) | `relicta.klarlabs.de/docs` |
|---|---|---|
| Infrastructure | Adds one more custom domain to the existing `relicta-docs` Pages project. Nothing else changes. | One Pages project can't serve under another's path. You'd need either a Worker or Cloudflare route to proxy `/docs/*`, or the two builds merged into one project. `klarlabs.de` DNS is at Hetzner, not Cloudflare, so a zone-level route isn't available without moving that zone. |
| Docs build | Only `site:` changes | Starlight needs `base: '/docs'`. Every internal link and asset path gets re-rooted, and the `verify-build` checks must be re-run against the new paths. |
| Time to cut over | Hours | Days. Not realistic before 2026-12-15. |
| Path mapping for redirects | 1:1 (`docs.relicta.tech/X` → `relicta-docs.klarlabs.de/X`) | Every docs path gets a `/docs` prefix |
| Single-origin benefits (one cookie or analytics scope, one place in search results) | No | Yes |

You can still consolidate under `/docs` later as a separate project, with `relicta-docs.klarlabs.de` redirecting there.

Why a one-level host and not `docs.relicta.klarlabs.de`: either works on Pages when DNS is external, but a single-level label is easier to manage. It also stays covered by Cloudflare's Universal SSL if `klarlabs.de` ever moves onto Cloudflare. Universal SSL covers only one level of subdomain.

## 2. Verified current state (2026-12-11)

These were read-only checks: `dig`, `curl`, `gh api`, `gh search code`, and the local source.

- `relicta.tech` and `docs.relicta.tech` are on Cloudflare nameservers (`byron`/`linda.ns.cloudflare.com`) and proxied (A records 104.21.16.103 and 172.67.167.61). Both return 200.
- `www.relicta.tech` doesn't resolve: it has no DNS record, and the owner confirmed this on 2026-12-11. No redirect rule is needed and nothing has to be done for it. It never served anything, so no links to it can exist.
- `relicta.klarlabs.de` and `relicta-docs.klarlabs.de` don't exist in DNS.
- **`klarlabs.de` DNS is at Hetzner** (`ns1.your-server.de`, `ns.second-ns.com`, `ns3.second-ns.de`), not Cloudflare. The new hostnames are therefore CNAMEs created at Hetzner. The Pages custom-domain flow for external DNS covers this.
- `klarlabs.de` has no CAA record, so any CA can issue a certificate and nothing blocks the Pages certificate.
- `relicta-site.pages.dev` and `relicta-docs.pages.dev` both return 200.
- **`relicta.tech` has no MX, SPF, or DMARC records.** `hello@relicta.tech` and `security@relicta.tech` almost certainly can't receive mail today. The owner should confirm no other mail forwarding exists.
- **GitHub private vulnerability reporting is disabled** on `relicta-tech/relicta` (`{"enabled":false}`). `SECURITY.md` gives "create a private security advisory on GitHub" as the fallback, but reporters can't use it right now. Together with the missing MX, this means **Relicta has no working private security channel today.**
- `relicta-tech/relicta`: Issues are enabled, Discussions are disabled, and the repo homepage field is empty. `relicta-site` also has an empty homepage field. Each of the 21 plugin repos sets its homepage to `https://github.com/relicta-tech/relicta`, which the migration doesn't affect.
- The marketing site has no 404 page, so **every unknown path returns 200** (for example `/zzz-nonexistent` → 200). Smoke checks must look at the page content, not only the status code.
- These docs links on the marketing site are **already broken** (404) on the live docs: `/cgp`, `/plugins/github`, `/plugins/npm`, `/plugins/docker`, `/plugins/slack`. That's a separate problem from the migration, but fixing them while the links are being changed anyway costs little. See decision D6.

## 3. Reference inventory

### 3.1 relicta-site (this repo)

| File:line | Current | Change |
|---|---|---|
| `astro.config.mjs:8` | `site: 'https://relicta.tech'` | `https://relicta.klarlabs.de` |
| `docs/astro.config.mjs:5` | `site: 'https://docs.relicta.tech'` | `https://relicta-docs.klarlabs.de`. Starlight builds `<link rel="canonical">`, `og:url` and the sitemap from this value. |
| `src/pages/blog/[...slug].astro:114` | hard-coded `https://relicta.tech/blog/${post.id}` in the X share link | Build it from `Astro.site` so it can't go stale again |
| `src/components/SiteHeader.astro:18` | `docs.relicta.tech` | new docs host |
| `src/components/SiteFooter.astro:17` | `docs.relicta.tech` | new docs host |
| `src/components/SiteFooter.astro:28` | `mailto:hello@relicta.tech` | **Owner decision D2.** Don't replace it with an address until someone confirms it receives mail. |
| `src/pages/index.astro:15, 370, 532, 568, 569` | `docs.relicta.tech/{install,mcp,}` | new docs host |
| `src/pages/product.astro:174, 183, 192, 201, 247, 315` | `docs.relicta.tech/plugins/*`, `/plugins`, `/mcp` | new docs host. The `/plugins/*` links already 404 (D6). |
| `src/pages/vision.astro:236, 238` | `docs.relicta.tech/{install,cgp}` | new docs host. `/cgp` already 404s, and `/governance` is the likely target (D6). |
| `docs/src/content/docs/index.mdx:69` | `Docs home: https://docs.relicta.tech` | new docs host |
| `README.md:35-36`, `docs/README.md:3` | deploy notes naming `docs.relicta.tech` | new hosts |

The search was `grep -rn "relicta\.tech"` with `node_modules`, `.git` and `dist` excluded. No other files reference the domain. `public/` (the casts and brand notes) refers only to GitHub, Homebrew and Go paths.

**Canonical metadata to add.** `src/layouts/BaseLayout.astro` emits no `<link rel="canonical">`, `og:url`, or `og:*` tags. Add a canonical link built from `new URL(Astro.url.pathname, Astro.site)`, plus `og:url`. Without them, search engines that reach the site through `relicta-site.pages.dev` or a redirect get no signal about which URL is canonical. The docs need no change beyond `site:`.

Optional: add a `src/pages/404.astro`, so unknown paths return a real 404 and smoke checks can tell a broken link from a working one.

### 3.2 relicta-tech/relicta (main CLI). Changes go in a separate PR under #427.

These come from `origin/main` at `247b693`. Re-check the default branch before editing.

| File:line | Current | Change |
|---|---|---|
| `SECURITY.md:17` | `security@relicta.tech (or create a private security advisory on GitHub)` | **Must change before expiry** (D3): first enable private vulnerability reporting, then point to it |
| `internal/mcp/server.go:408, 505` | `WebsiteURL: "https://relicta.tech"` | `https://relicta.klarlabs.de`. This is compiled into the binaries, so released versions keep the old URL (see §7). |
| `docs/recording-scripts/record-quickstart.sh:57` | `docs.relicta.tech` | new docs host. The next recording picks it up. |
| `docs/internal/landing-page-enrichment.md:3, 284` | `relicta.tech`, `docs.relicta.tech/cgp/` | update, or mark the doc as historical |
| `docs/plugin-system-architecture.md:415` | `registry.relicta.tech/plugins.json` | It's a design note, and that host never existed. Replace it with the real registry URL (below). |

`gh search code "relicta.tech" --owner relicta-tech` returned only these files in the main repo. Its index **missed relicta-site** entirely, though, so don't treat it as complete. The owner should grep each local clone (CLI, `relicta-action`, `homebrew-tap`, `relicta-plugin-sdk`, the plugin repos) before merging the CLI PR.

**Org-wide sweep (2026-12-11).** I cloned the default branch of all 41 `relicta-tech` repos (shallow) and grepped them. I also checked every repo's website field, the org profile fields, and the release bodies of relicta, relicta-action, relicta-plugin-sdk, homebrew-tap and migrate.
- **Files referencing the domain:** besides this repo and the CLI files above, only `.github/profile/README.md` (the public org page's Website and Documentation links; fixed in relicta-tech/.github#1) and the relicta-hub fixture below (fixed in relicta-tech/relicta-hub#53).
- **Clean:**
  - every repo "Website" field (empty, or pointing at the GitHub repo)
  - the org profile (no blog or email set)
  - the Homebrew tap formula (homepage is the GitHub repo)
  - the plugin registry, every `go.mod`, relicta-action, and the plugin repos
  - every release body checked

`relicta-hub` mentions `https://app.relicta.tech` only as a CORS fixture in `internal/api/router_test.go:197`. It isn't served anywhere. Changing it is optional.

### 3.3 Things that stay the same (registry, GitHub and Go paths)

None of these depend on `relicta.tech`, so the migration leaves them alone:

- **Go module paths:** `github.com/relicta-tech/relicta/v4`, `github.com/relicta-tech/relicta-plugin-sdk`, `github.com/relicta-tech/relicta-hub`. No vanity import domain is used, so `go install` and `go get` and pkg.go.dev keep working.
- **Official plugin registry:** `OfficialRegistryURL = https://raw.githubusercontent.com/relicta-tech/relicta/main/plugins/registry.yaml` (`internal/plugin/manager/registry.go:20`). It's hosted on GitHub, so released binaries keep resolving plugins.
- **Homebrew:** `brew install relicta-tech/tap/relicta` uses the GitHub tap.
- **GitHub Action:** `relicta-tech/relicta-action`.
- **Release assets:** GitHub Releases.
- **GitHub organization:** stays `relicta-tech`. The org name contains the old domain as a word but doesn't depend on it.

Guardrail for the CLI PR: don't change any module path, import path, registry URL, or tap name. A rename like that breaks every existing install and isn't part of #427.

## 4. Contacts (verified replacements only)

No `@klarlabs.de` mailbox was verified for Relicta. `klarlabs.de` has an MX record (`www4.your-server.de`), but that shows only that the domain accepts mail. It doesn't show that any given mailbox exists or is read. This plan doesn't propose an address.

| Purpose | Current | Verified replacement available now | Owner action |
|---|---|---|---|
| Security reports | `security@relicta.tech` (no MX, so probably dead already) | **None.** Private vulnerability reporting is disabled. | D3: enable private vulnerability reporting on `relicta-tech/relicta` (Settings → Code security). Then make it the primary channel in `SECURITY.md`. Optionally add a mailbox, but only after it's created and a test message has been received. |
| General contact (footer) | `hello@relicta.tech` | GitHub Issues on `relicta-tech/relicta` (enabled). Discussions are disabled. | D2: link the footer to Issues, to Discussions (once enabled), or to a mailbox once one exists and has been tested. |

## 5. Cutover sequence (all steps manual, by the owner)

Times are in Europe/Berlin. **Before step 1:** check with the registrar the exact moment `relicta.tech` expires, the time zone, and whether there's an auto-renew or redemption grace period. Every step that depends on the old domain must be finished by then.

### 5.1 Dashboard steps for Phase A (owner, in the browser)

`klarlabs.de` is **not** a Cloudflare zone, so there are no Cloudflare DNS records to create for it. The CNAMEs go in at Hetzner (DNS console for `klarlabs.de`). In Cloudflare you only attach the custom domains to the Pages projects.

1. Cloudflare dashboard → **Workers & Pages** → project **`relicta-site`** → **Custom domains** tab → **Set up a custom domain** → enter `relicta.klarlabs.de` → Continue. Cloudflare notices the zone isn't on Cloudflare and shows **"Begin CNAME setup"**. Note the target it shows (expected: `relicta-site.pages.dev`) and confirm.
2. Hetzner DNS console → zone `klarlabs.de` → **Add record**: Type `CNAME`, Name `relicta`, Value `relicta-site.pages.dev.` (with the target Cloudflare showed, if different), TTL `300`.
3. Cloudflare → **Workers & Pages** → project **`relicta-docs`** → **Custom domains** → **Set up a custom domain** → `relicta-docs.klarlabs.de` → **Begin CNAME setup** (expected target `relicta-docs.pages.dev`).
4. Hetzner → zone `klarlabs.de` → **Add record**: Type `CNAME`, Name `relicta-docs`, Value `relicta-docs.pages.dev.`, TTL `300`.
5. Back in each project's **Custom domains** tab, wait until the status turns from *Verifying* / *Initializing* to **Active** (the certificate is issued then; usually minutes, sometimes up to a few hours). Then run S1–S2 (§6).
6. Phase C (after the site PR is merged and deployed): Cloudflare → zone **`relicta.tech`** → **Rules** → **Redirect Rules** → **Create rule** → *Single Redirect*:
   - Rule name `relicta.tech → relicta.klarlabs.de`; *Custom filter expression*: Field `Hostname`, Operator `equals`, Value `relicta.tech`; Then: Type **Dynamic**, Expression `concat("https://relicta.klarlabs.de", http.request.uri.path)`, Status code **301**, tick **Preserve query string** → Deploy.
   - Second rule `docs.relicta.tech → relicta-docs.klarlabs.de`: Hostname equals `docs.relicta.tech`; Expression `concat("https://relicta-docs.klarlabs.de", http.request.uri.path)`; **301**; **Preserve query string** → Deploy.
   - Leave the existing `relicta.tech` / `docs.relicta.tech` custom domains attached to the Pages projects (needed for rollback R1).

### Phase A: new hosts alongside the old ones (Dec 11–12, no impact on users). **DONE 2026-12-11**

1. In Cloudflare → Workers & Pages → `relicta-site` → Custom domains → add `relicta.klarlabs.de`. Pages shows the CNAME target, which should be `relicta-site.pages.dev`.
2. At Hetzner DNS for `klarlabs.de`, create `relicta CNAME relicta-site.pages.dev.` with TTL 300.
3. Repeat for docs: add `relicta-docs.klarlabs.de` on the `relicta-docs` project, and create `relicta-docs CNAME relicta-docs.pages.dev.` at Hetzner.
4. Wait until both custom domains show **Active** in Pages, with the certificate issued. Then run smoke checks S1–S2. Both hosts are serving the current build at this point, with canonical URLs still pointing to the old domains. That's harmless.

### Phase B: site content PR (Dec 12). **DONE 2026-12-11, #26 → `01ae928`**

5. Open a relicta-site PR with the changes in §3.1: canonical tag, `site:` values, links, the share URL, the README, and the contact link per D2. CI (`build.yml` and `verify-build`) must pass.
6. Merge. `deploy.yml` deploys both projects. Run smoke checks S3–S4 on the new hosts. The old hosts serve the same build with canonical URLs on the new hosts.

### Phase C: redirects from the old domain (Dec 12–13, while you still control it). **DONE 2026-12-11, both 301s verified**

7. In the Cloudflare `relicta.tech` zone → Rules → Redirect Rules, create two Single Redirects:
   - `http.host eq "relicta.tech"` → dynamic `concat("https://relicta.klarlabs.de", http.request.uri.path)`, preserve query string, **301**
   - `http.host eq "docs.relicta.tech"` → dynamic `concat("https://relicta-docs.klarlabs.de", http.request.uri.path)`, preserve query string, **301**

   Redirect Rules run before the request reaches Pages, so leave the old custom domains attached. Then rollback (R1) is just turning the rules off.
8. Run smoke check S5 against old URLs, including deep links.

### Phase D: CLI and security contact (before Dec 15)

9. D3: enable private vulnerability reporting on `relicta-tech/relicta`.
10. Open the CLI PR from §3.2 (SECURITY.md, MCP `WebsiteURL`, the docs). Merge it. Cutting a release is a separate owner decision (D5). The SECURITY.md change takes effect on merge, without a release.
11. Optional: set the repo "Website" field on `relicta-tech/relicta` and `relicta-site` to `https://relicta.klarlabs.de`.

### Phase E: expiry (Dec 15) and afterwards

12. Re-run S5 on the morning of Dec 15, then once more after expiry. The second run should fail with an NXDOMAIN or registrar parking page, which is expected. Record the result on #427.
13. After the domain has dropped and the redemption window has passed: remove the `relicta.tech` and `docs.relicta.tech` custom domains from both Pages projects, and delete the `relicta.tech` zone from Cloudflare.

## 6. Smoke checks

The marketing site answers every path with 200 (see §2), so these checks match on the page content, not only the status code.

```sh
# S1/S2 — new hosts serve the site, with valid TLS
curl -fsS https://relicta.klarlabs.de/ | grep -q '<title>Relicta'
curl -fsS https://relicta-docs.klarlabs.de/install/ | grep -qi 'Install'
curl -sI https://relicta.klarlabs.de/ | head -1          # HTTP/2 200; curl fails on a bad certificate

# S3 — canonical URLs point to the new hosts (after the Phase B deploy)
curl -fsS https://relicta.klarlabs.de/product | grep -o '<link rel="canonical"[^>]*>'
curl -fsS https://relicta-docs.klarlabs.de/install/ | grep -o '<link rel="canonical"[^>]*>'
#   expect href="https://relicta.klarlabs.de/product" and "https://relicta-docs.klarlabs.de/install/"

# S4 — no references to the old domain left in the deployed HTML
for u in / /product /vision /open-source /blog/; do
  curl -fsS "https://relicta.klarlabs.de$u" | grep -c 'relicta\.tech' ; done   # expect 0 on every line
curl -fsS https://relicta-docs.klarlabs.de/ | grep -c 'relicta\.tech'           # expect 0

# S5 — old URLs redirect 301 to the same path on the new hosts
for u in https://relicta.tech/ https://relicta.tech/blog/why-ai-agents-need-permission \
         https://docs.relicta.tech/install/ https://docs.relicta.tech/mcp/?x=1; do
  curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" "$u"; done
#   expect 301 plus the matching relicta.klarlabs.de / relicta-docs.klarlabs.de URL, query string kept
```

Also open the new hosts in a browser and click through the header and footer links: GitHub, Docs, Contact.

## 7. Rollback and what can't be undone

### While the old domain is still under control (until expiry)

- **R1, redirects cause trouble:** turn off the two Redirect Rules. The old custom domains are still attached, so `relicta.tech` serves the site again right away. Browsers that have already cached a 301 keep going to the new host, which serves the same content, so the effect is harmless.
- **R2, the site PR causes trouble:** revert the PR on `main`. `deploy.yml` redeploys the previous build. Pages also has an instant "Rollback to this deployment" in its deployment list.
- **R3, a new host is broken:** remove the custom domain or the Hetzner CNAME. The old domain is untouched as long as R1 has been applied.
- **R4, call off the expiry:** **Not available. D4 rules out renewal.** Renewing would have been the only complete rollback. Once the domain lapses on 2026-12-15, R1–R3 stop working too, because there is no old domain left to roll back to.

### After expiry (and after any grace period)

- **The redirects stop.** Every old link fails: external backlinks, links in GitHub issues and READMEs of old releases, social posts, and search results. Search engines get at most about two days of 301s. Expect most of the search ranking built up on `relicta.tech` to be lost.
- **The release notes must tell users to upgrade.** Older binaries advertise a domain the project no longer owns. The text is in `CHANGELOG.md` under `[Unreleased]` (relicta-tech/relicta#428) and goes into the release body.
- **Released CLI binaries** still report `https://relicta.tech` as `WebsiteURL` in the MCP server metadata. This field only labels the server, so nothing breaks functionally. But it then points at a domain someone else can register.
- **Someone else can register the domain.** A new registrant could serve any content at URLs that Relicta material still links to, and could set up MX records to receive mail sent to `security@relicta.tech`. That's why the security contact change (D3, steps 9–10) must ship before expiry, and why nothing new should ever point at `relicta.tech`.
- **Installs, Go modules, plugin registry, Homebrew, and the GitHub Action:** unaffected (§3.3).
- **Mail:** no change, since there's no MX today. Anyone who still writes to the old addresses gets a bounce.

## 8. Owner decisions still open

| # | Decision | Recommendation |
|---|---|---|
| D1 | Docs host: `relicta-docs.klarlabs.de` or `relicta.klarlabs.de/docs` | `relicta-docs.klarlabs.de` (§1) |
| D2 | General contact in the site footer | GitHub Issues link until a mailbox exists and has been tested. Don't name an address that hasn't been verified. |
| D3 | Security channel | Enable private vulnerability reporting now, and make it the primary channel. Add a mailbox only once it exists and a test message has arrived. |
| D4 | Renew `relicta.tech`, or let it lapse | **Decided 2026-12-11: not renewed.** The 301s stop at expiry, and anyone can register the domain afterwards (§7). |
| D5 | Cut a CLI release that includes the new `WebsiteURL` and SECURITY.md before Dec 15 | SECURITY.md takes effect on merge. A release only updates the MCP metadata in the binaries, so it can wait for the next scheduled release. |
| D6 | Fix the already-broken docs links (`/cgp`, `/plugins/{github,npm,docker,slack}`) in the same PR | Yes. Map `/cgp` → `/governance/` and `/plugins/<name>` → `/plugins/#<name>`, after confirming the anchors exist. |
| D7 | Add `404.astro` and canonical and `og:` tags to the marketing site | Yes for canonical and `og:url` (needed for the migration). 404 page is optional. |
| D8 | Redirect status: 301 straight away, or 302 first | 301. The target serves the same content, and there are only about two days left for crawlers to see it. |
| D9 | Exact expiry date | **Decided 2026-12-11: expires 2026-12-15**, as confirmed in Cloudflare Registrar. With D4, any grace period is irrelevant. |
