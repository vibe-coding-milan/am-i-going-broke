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
| 5 | Accurate application structured data matching public copy; verify AI crawler access | Deployed; public access and verified crawler visits recorded below |
| 6 | Deploy verified changes; inspect live URLs and submit the sitemap in Search Console | Complete; sitemap accepted and URLs inspected December 1; crawl requests accepted |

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

## Search-engine acceptance

Initial November 30 checkpoint: Search Console access was unavailable on the locked Mac. These signed-in steps were completed December 1 as recorded below. The live robots file also advertises the sitemap for automatic discovery.

Verified crawler visitation is recorded below. December 3 Search Console evidence below confirms post-release homepage recrawling and guide index inclusion. AI citations remain unconfirmed; search-performance evidence is still minimal. Physical-device and real-account Drive authorization/transfer acceptance are outside these isolated browser checks.

## Crawler and search baseline — November 30, 2026, 20:51 UTC

A follow-up review checked the available domain access logs without changing the application or hosting configuration. Ten log files yielded 718 unique parsed requests after deduplicating overlapping rotated logs. Available HTTPS logs cover November 23–30, with a separate older HTTP log from April 27; this is a limited retained-log sample, not continuous coverage since April. The last parsed request was November 30 at 20:47 UTC.

Crawler identification requires both the claimed user agent and a matching IP in the provider's published ranges, retrieved at review time. Raw IP addresses and filtered request evidence remain private in ignored operational storage. Queries, referrers, and ordinary visitor records were not included in the exported crawler evidence. Matching current ranges is evidence of provider origin, not proof of indexing.

| Crawler | Verified requests | Observed result |
| --- | --- | --- |
| Googlebot | 10 | Nine 200 responses and one 304. Requested robots.txt six times, plus privacy.html, index.html, and two icon resources. Last verified request: November 30 at 10:03 UTC, before deployment. |
| OAI-SearchBot | 1 | Retrieved robots.txt with HTTP 200 on November 30 at 20:43 UTC, after the 20:30 UTC deployment. No verified content-page fetch was observed in this sample. |
| bingbot | 0 | No IP-verified visit observed in the retained sample. |
| PerplexityBot | 0 | No IP-verified visit observed in the retained sample. |
| ChatGPT-User / Perplexity-User | 0 | No IP-verified visit observed in the retained sample. |

There were additional user-agent claims that did not match the providers' published IP ranges. These include the earlier synthetic access tests and are excluded from the verified counts. No verified Googlebot request occurred after this deployment in the reviewed sample. OpenAI's post-deployment robots fetch establishes access to the updated discovery instructions, not that its search index has ingested the homepage, guide, or sitemap. Missing verified visits do not establish a crawler block.

A public web-search check for `site:amigoingbroke.me` and the quoted domain plus cash returned no results through the available search tool at this checkpoint. This is a search baseline only: it does not establish Google's or Bing's complete index state and does not provide impressions or ranking data. Those require the relevant webmaster reports.

The signed-in browser remained inaccessible on the locked Mac. The owner confirmed they were still away and requested completion of the available checks. Search Console URL Inspection, inspection of the original report's affected URLs, explicit sitemap submission, and search-performance review therefore remain pending. No browser authentication or search-engine submission was performed.

Verification sources:

- [Google request verification](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) and [common crawler IP ranges](https://developers.google.com/static/crawling/ipranges/common-crawlers.json)
- [Bingbot IP ranges](https://www.bing.com/toolbox/bingbot.json)
- [OpenAI search crawler IP ranges](https://openai.com/searchbot.json) and [user-fetcher IP ranges](https://openai.com/chatgpt-user.json)
- [Perplexity crawler IP ranges](https://www.perplexity.ai/perplexitybot.json) and [user-fetcher IP ranges](https://www.perplexity.ai/perplexity-user.json)

### Next comparison

Once signed-in access is available, submit the sitemap and save Search Console's homepage/guide index status, selected canonical, and current impressions/clicks. Compare a later retained-log sample for verified post-deployment page and sitemap fetches. Then review search impressions and actual retrieval/citations before expanding content. No monitoring schedule existed at this baseline checkpoint. A single follow-up was subsequently scheduled for December 3 at 10 AM America/New_York.

## Search Console completion — December 1, 2026

Completed in the existing verified domain property while signed into the owner's Workspace account:

- Submitted `https://amigoingbroke.me/sitemap.xml`. Search Console shows Success, submitted and last read December 1, 2026, with four discovered pages and zero videos.
- Inspected `https://amigoingbroke.me/`. Google reports “URL is on Google” and “Page is indexed.” Crawl and indexing are allowed, the last recorded fetch was successful, and the user-declared and Google-selected canonical both identify the inspected HTTPS root URL. The recorded smartphone crawl was November 21, 2026 at 4:56:57 AM as displayed in the browser, before the discoverability release. The sitemap is associated with this URL.
- Requested updated homepage indexing. The live-page eligibility check completed, and Google confirmed “Indexing requested” and addition to a priority crawl queue.
- Inspected `https://amigoingbroke.me/how-it-works.html`. Google has discovered it through the sitemap but reports “Discovered - currently not indexed,” with no prior crawl or indexed canonical available. Requested indexing; the live eligibility check completed and Google again confirmed addition to the priority crawl queue. Acceptance of this request does not confirm guide indexing.
- Reviewed both original exclusion categories. The November 26 report snapshot lists one alternate canonical page, `https://amigoingbroke.me/index.html` (last crawled November 23), and one redirected page, `http://amigoingbroke.me/` (last crawled November 21). These are expected variants of the indexed HTTPS root. No Validate Fix action was started because these exclusions are intentional; the explicit index.html URL now also redirects following the release.
- Recorded the Performance report's displayed Web (text) baseline: zero clicks, one impression, 0% CTR, and average position 3. The selected preset was three months; the chart's available dates were October 27–November 29, 2026. Query detail showed no data. A single impression is too little evidence for meaningful ranking or traffic conclusions.

The aggregate page-indexing snapshot was last updated November 26 and showed three indexed pages and two excluded pages, so it predates the new guide. Sitemap submission and individual inspection results are more current than that aggregate snapshot. No website code or hosting change was necessary during this session.

The December 3 follow-up should check for a new homepage crawl, the guide entering the index, further verified content/sitemap fetches, and updated performance evidence. Search Console submission and original-notice investigation are now complete. AI citations and future index decisions remain external outcomes.

## Scheduled follow-up — December 3, 2026

The single scheduled follow-up is complete. No public-access defect was found, and no application code or hosting configuration was changed or deployed. The one-time automation was deleted after completing this check; no ongoing monitoring remains scheduled.

### Confirmed indexing progress

Signed-in Search Console URL Inspection now reports both the homepage and the how-to guide as “URL is on Google” and “Page is indexed.” Both permit crawling and indexing, have a successful fetch, use Googlebot smartphone, and have matching user-declared and Google-selected canonical URLs.

| URL | Last crawl displayed by Search Console | Change from December 1 inspection |
| --- | --- | --- |
| `https://amigoingbroke.me/` | December 1, 2026, 7:00:50 PM | A post-release crawl is now recorded; the previous recorded crawl was November 21. |
| `https://amigoingbroke.me/how-it-works.html` | December 1, 2026, 3:00:33 AM | The guide is now indexed, replacing “Discovered - currently not indexed.” |

Times above are transcribed as displayed in the signed-in browser. Both inspections associate the sitemap with the URL. No repeat indexing requests were submitted. The overview still shows three indexed and three excluded pages; aggregate reporting can lag individual URL Inspection, so those counts are not treated as evidence against the inspected guide's indexed status.

Performance remains one impression, zero clicks, 0% CTR, and average position 3 in the selected three-month Web (text) report, with chart dates October 27–December 1, 2026. Query detail still shows no data. The sample remains too small to judge ranking or traffic effects. Public searches for `site:amigoingbroke.me` and the quoted domain plus cash returned no results through the available search tool; this limited result does not contradict Search Console's direct index confirmation.

### Verified crawler comparison

The retained sample now contains 1,537 unique parsed requests across ten overlapping/rotated log files, deduplicated by complete log line. The earliest record is still the separate April HTTP entry; recent HTTPS retention has rolled forward. The latest parsed record is December 3 at 19:38 UTC. Provider IP ranges were refreshed from the official sources listed above. Raw IP evidence remains private, and ordinary visitor details are not published.

| Crawler | Verified requests after the November 30 deployment in this retained sample | Evidence |
| --- | --- | --- |
| Googlebot | 80 | 78 HTTP 200 and two 301 responses, including five root-page fetches, two guide fetches, one sitemap fetch, three robots fetches, and two explicit index.html redirects; remaining fetches are other resources. |
| OAI-SearchBot | 9 | All returned 200 for robots.txt. This is up from one such verified request at the initial checkpoint; no verified content-page fetch was observed. |
| GPTBot | 2 | Both returned 200 for sitemap.xml. GPTBot is a training crawler, not proof of OpenAI search ingestion. |
| bingbot / PerplexityBot | 0 | No requests matching the published provider ranges were observed in this retained sample. |

The total retained Googlebot count is 88, including eight pre-deployment requests. Rolling retention differs from the November 30 sample, so these are sample counts rather than lifetime totals. Unverified user-agent claims, including Google-InspectionTool claims that did not match the selected feed, were excluded; they are not automatically labeled spoofed or genuine. Synthetic public access tests are not counted as verified provider visits.

The first hosting-log attempt timed out after 60 seconds; one retry completed successfully. Browser permission review initially timed out as well; its single retry succeeded and allowed the signed-in checks above. Neither transient failure indicated a public website defect.

### Public release health

All 23 public frontend files still match release bytes over HTTPS. All four sitemap URLs return 200 directly, robots.txt advertises the sitemap, and canonical 301 redirects preserve paths and query strings. The homepage returns the explanatory content for the six synthetic search/fetcher user agents tested. These health checks do not establish provider index inclusion on their own.

The indexing milestone for the guide is achieved. More traffic evidence and actual AI retrieval/citations may develop over time, but no further change is justified by this check.
