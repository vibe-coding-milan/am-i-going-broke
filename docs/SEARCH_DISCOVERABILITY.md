# Search discoverability

## Objective and baseline

Make the public description and help content for Am I Going Broke? easy to discover and retrieve through conventional search and AI search. Private financial plans are not public search content.

The November 9, 2026 Search Console notification lists “Alternate page with proper canonical tag” and “Page with redirect.” These are expected when duplicate URLs identify a preferred destination. The notification alone does not establish that the canonical homepage is excluded. Confirm the affected URLs and Google's selected canonical in Search Console before treating either category as an error.

Public checks on November 30, 2026 found:

- The HTTPS homepage returns 200, identifies `https://amigoingbroke.me/` as canonical, and has no observed `noindex` directive.
- HTTP resolves to HTTPS. The HTTPS `www` homepage and `/index.html` return duplicate content with the preferred canonical.
- The live robots file permits public-page crawling but has no sitemap declaration. `/sitemap.xml` returns 404.
- The homepage title contains only the domain, has no meta description, and provides mostly interactive controls rather than explanatory copy.
- Policy pages have their own titles, descriptions, and canonical URLs.

## Incremental delivery

Each step receives local verification and a recorded result. Source changes, deployment, live verification, and confirmed indexing are separate milestones.

| Step | Work | Status |
| --- | --- | --- |
| 1 | Descriptive homepage title and meta description in the initial HTML | Deployed; metadata verified live |
| 2 | Visible product explanation and linked how-to/FAQ content, readable without JavaScript | Deployed; browser checks passed live |
| 3 | Sitemap, robots declaration, and explicit build/deployment inclusion | Deployed; files verified live |
| 4 | Consistent canonical links and permanent redirects for duplicate homepage URLs | Deployed; permanent redirects verified live |
| 5 | Accurate application structured data matching public copy; verify AI crawler access | Deployed; public user-agent fetches passed; actual visitation remains external |
| 6 | Deploy verified changes; inspect live URLs and submit the sitemap in Search Console | Deployment/live checks complete; Search Console inspection/submission pending |

## Step 1: homepage metadata

The homepage title is now “Am I Going Broke? — Cash Flow Forecast Calculator.” The meta description explains cash-balance forecasts, recurring income, bills, one-time expenses, and scenario exploration. Both are delivered as ordinary HTML and require no JavaScript execution. The existing canonical URL is retained.

Verify the source and generated package contain exactly one nonempty title and description, and the expected canonical. Run `npm run check` and `npm run build:web`. A search engine may choose a different displayed title or snippet; metadata does not guarantee indexing or ranking.

Initial step-1 checkpoint: local source only at that time. The full release is now deployed as recorded below. Search Console submission remains pending.

Verification on November 30, 2026:

- `npm run check` passed syntax, 82 local link checks, and all JavaScript regressions, including application/scheduling checks in America/New_York and Pacific/Auckland.
- PHP is unavailable locally; server lint and tests were not run and remain a CI requirement before publication.
- `npm run build:web` produced the expected 20-file package. Parsed source and packaged HTML each contain exactly one expected title, one nonempty meta description, and the correct canonical; packaged homepage bytes match source exactly.
- `git diff --check` passed. This step changes metadata and documentation only, with no visible layout change requiring screenshot review.

## Subsequent acceptance

- Public explanations must describe actual capabilities and be accessible through ordinary links. Check desktop and narrow-screen presentation when visible content changes.
- Sitemap entries must be canonical public pages returning 200. Keep private data, API endpoints, and authorization callbacks out of the sitemap. Robots rules do not replace server access controls.
- Preserve crawling for public resources needed to understand the pages. Review the existing hosted robots file before replacing it; the initial baseline file was supplied separately from the repository.
- Review permanent redirects against the real Apache configuration, preserving paths and query strings and avoiding loops or changes to OAuth callbacks.
- OAI-SearchBot controls OpenAI search discovery; GPTBot training permission is independent. PerplexityBot is for Perplexity search. Verify hosting security rules and actual crawler logs where available; a successful request with a spoofed user agent does not prove a real crawler can connect.
- Search Console URL Inspection must establish the canonical homepage's actual index status. After deployment, submit the sitemap and request indexing as appropriate. Record observations without promising inclusion or citations.

## References

- [Google canonicalization](https://developers.google.com/search/docs/crawling-indexing/canonicalization)
- [Google AI features and websites](https://developers.google.com/search/docs/appearance/ai-features)
- [OpenAI crawlers](https://developers.openai.com/api/docs/bots)
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

## Full discoverability release

The homepage now includes a visible explanation below Transactions, a link to the new how-to/FAQ page, descriptive metadata, and WebApplication JSON-LD describing the actual app. The guide uses the existing policy-page layout and covers first use, recurring payments, unpaid gaps, examples, backups, optional Drive sync, and limitations. Both pages expose explanatory text in their initial HTML.

The XML sitemap lists the homepage, guide, and two policies. The versioned robots file preserves the previously observed public rules and adds the sitemap URL. Its wildcard group permits Googlebot, Bingbot, OAI-SearchBot, and PerplexityBot to crawl public pages; no bot-specific group overrides it. This preserves existing training-crawler permissions as well. No special AI text file or API is required for this release.

Hosting inspection found no existing `.htaccess` or physical robots file in the site's document root; the previously served robots response appears to be supplied by hosting. The new root Apache configuration redirects the www host to the established HTTPS non-www host, preserving path and query. It redirects explicit `/index.html` requests to `/` using THE_REQUEST to avoid a loop when Apache internally resolves DirectoryIndex. HTTP-to-HTTPS handling remains with hosting. Policy navigation now links directly to `/`.

The web package includes 23 public frontend files; Apache configuration is excluded from the portable frontend and explicitly included in website deployment. Deployment also includes the guide, robots file, and sitemap, with required-file checks and HTTP smoke checks. Server-only configuration and existing backup handling remain in place.

Search Console inspection/submission and actual search-engine indexing are separate from successful deployment.

Local release checks passed on November 30, 2026: syntax, 95 local link checks, and 175 JavaScript test executions (including 53 application/scheduling cases in each of two time zones). The 23-file frontend package builds successfully. Isolated Chromium checks at 320px, 390px, and 1440px passed in light and dark themes: fictional example entry, personal balance persistence after reload, guide navigation, correct guide canonical, no horizontal overflow, and no page script errors. With JavaScript disabled, homepage explanatory text, guide navigation, and FAQ content remain accessible. Homepage JSON-LD parses as WebApplication. Desktop/light guide and narrow/dark homepage screenshots were visually reviewed. PHP checks subsequently passed in CI as recorded below.

## Publication and live verification — November 30, 2026

- Merged [PR #59](https://github.com/vibe-coding-milan/am-i-going-broke/pull/59) as release `f8484cc42718d41374024ff806e0493ca8003061` after [CI run 46505838610](https://github.com/vibe-coding-milan/am-i-going-broke/actions/runs/46505838610) passed. CI included 175 JavaScript test executions, PHP syntax checks, 61 Drive service assertions, and eight shared plan-contract cases. Service tests use simulated Google responses.
- The staged local Git tree exactly matched the published release tree. The existing guarded deployment script was run in preview mode, showing exactly eight public files to add/replace, then in deploy mode with private backups. This release was deployed through the script using the existing local private configuration, rather than by dispatching a GitHub Actions deployment run.
- All 23 public frontend files match the released bytes over HTTPS. All four sitemap destinations return 200 directly; the sitemap is served as application/xml and robots.txt as text/plain with its sitemap declaration.
- Live www-host and explicit index.html redirects return 301, preserve query strings, and retain nested guide paths. The canonical homepage returns 200 without a redirect loop.
- Homepage requests using Googlebot, bingbot, OAI-SearchBot, PerplexityBot, ChatGPT-User, and Perplexity-User user agents return 200 with the public explanatory text. These requests verify ordinary user-agent handling, not access from providers' real IP ranges or actual indexing.
- Isolated production Chromium checks at 320px, 390px, and 1440px in both themes passed examples, personal-balance persistence, help navigation, and no horizontal overflow or page errors. Explanatory text and FAQ navigation remain available without JavaScript. Production desktop/light homepage and narrow/dark guide screenshots were visually reviewed. Tests used fictional local data and did not authorize Drive or modify personal cloud plans.
- Local screenshot, preview/deployment logs, and verification output are retained in ignored operational storage. They are not published as website content.

## Remaining search-engine acceptance

Search Console URL Inspection and explicit sitemap submission were not performed: access to the signed-in browser was unavailable because the Mac was locked. The live robots file advertises the sitemap for automatic discovery. Once signed-in access is available, submit `https://amigoingbroke.me/sitemap.xml`, inspect the canonical homepage and guide, review the original report's affected URLs, and request indexing where appropriate. Existing duplicate/redirect exclusions can remain expected after consolidation.

Actual crawler visitation, index inclusion, search appearance, and AI citations remain unconfirmed. Physical-device and real-account Drive authorization/transfer acceptance are outside these isolated browser checks.
