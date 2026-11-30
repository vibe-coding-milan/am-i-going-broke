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
| 1 | Descriptive homepage title and meta description in the initial HTML | Complete locally; checks passed; not deployed |
| 2 | Visible product explanation and linked how-to/FAQ content, readable without JavaScript | Complete locally; browser checks passed |
| 3 | Sitemap, robots declaration, and explicit build/deployment inclusion | Complete locally |
| 4 | Consistent canonical links and permanent redirects for duplicate homepage URLs | Implemented; live verification pending |
| 5 | Accurate application structured data matching public copy; verify AI crawler access | Implemented; actual crawler visitation remains external |
| 6 | Deploy verified changes; inspect live URLs and submit the sitemap in Search Console | Pending |

## Step 1: homepage metadata

The homepage title is now “Am I Going Broke? — Cash Flow Forecast Calculator.” The meta description explains cash-balance forecasts, recurring income, bills, one-time expenses, and scenario exploration. Both are delivered as ordinary HTML and require no JavaScript execution. The existing canonical URL is retained.

Verify the source and generated package contain exactly one nonempty title and description, and the expected canonical. Run `npm run check` and `npm run build:web`. A search engine may choose a different displayed title or snippet; metadata does not guarantee indexing or ranking.

Publication status: local source only; no deployment or Search Console submission performed.

Verification on November 30, 2026:

- `npm run check` passed syntax, 82 local link checks, and all JavaScript regressions, including application/scheduling checks in America/New_York and Pacific/Auckland.
- PHP is unavailable locally; server lint and tests were not run and remain a CI requirement before publication.
- `npm run build:web` produced the expected 20-file package. Parsed source and packaged HTML each contain exactly one expected title, one nonempty meta description, and the correct canonical; packaged homepage bytes match source exactly.
- `git diff --check` passed. This step changes metadata and documentation only, with no visible layout change requiring screenshot review.

## Subsequent acceptance

- Public explanations must describe actual capabilities and be accessible through ordinary links. Check desktop and narrow-screen presentation when visible content changes.
- Sitemap entries must be canonical public pages returning 200. Keep private data, API endpoints, and authorization callbacks out of the sitemap. Robots rules do not replace server access controls.
- Preserve crawling for public resources needed to understand the pages. Review the existing hosted robots file before replacing it; it is currently separate from the repository.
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

Release validation and publication results will be appended after checks and live verification. Search Console inspection/submission and actual search-engine indexing are separate from successful deployment.

Local release checks passed on November 30, 2026: syntax, 95 local link checks, and 175 JavaScript test executions (including 53 application/scheduling cases in each of two time zones). The 23-file frontend package builds successfully. Isolated Chromium checks at 320px, 390px, and 1440px passed in light and dark themes: fictional example entry, personal balance persistence after reload, guide navigation, correct guide canonical, no horizontal overflow, and no page script errors. With JavaScript disabled, homepage explanatory text, guide navigation, and FAQ content remain accessible. Homepage JSON-LD parses as WebApplication. Desktop/light guide and narrow/dark homepage screenshots were visually reviewed. PHP checks remain required in CI.
