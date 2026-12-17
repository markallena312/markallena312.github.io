PORTFOLIO — SEARCH INDEXING DISABLED BY REQUEST

Open index.html to preview. Upload index.html, style.css, and assets/ together to replace the previous version on your host. Do not upload this README or the ZIP as public site content.

Changes:
- Page-wide robots directives: noindex, nofollow, nosnippet, noimageindex, noarchive.
- The noindex request covers the entire page, including your visible name and experience.
- Neutral browser title and description; your name remains visible in the portfolio.
- Page-wide no-referrer policy and noreferrer/nofollow on external project links.
- Removed Google Fonts requests; uses local fallback fonts. No analytics scripts included.

Important limits:
- These are crawler instructions, not password protection. They cannot guarantee privacy, prevent copying, or stop all bots, caches, hosting logs, destination-site tracking, or archives.
- noarchive is only a request to services that support it, not a cache-control header.
- No robots.txt crawl block is included: search engines must fetch the HTML to discover noindex. Remove any existing rule blocking this page if you want its noindex directive processed.
- Previously indexed content may remain until recrawled. Use the search engine's removal tools when needed.
- The HTML rules do not protect a public GitHub repository, other pages, old versions, or independently accessible image URLs. Do not upload NDA documents, original ZIPs, or private files to a public repository.
- Server-enforced authentication is needed for private access. Cache-Control: no-store and X-Robots-Tag response headers require support/configuration at the host; this package does not configure them.
- NDA permission requirements still apply. Client names, screenshots, project links, and experience entries remain in this version; their publication has not been cleared.

Reference: https://developers.google.com/search/docs/crawling-indexing/block-indexing

LATEST UPDATE
Upload index.html, style.css, assets/, 404.html and robots.txt to your domain root. Keep this README local.
All HTML pages in this package contain noindex. robots.txt discourages crawling screenshot files under /assets/ but deliberately allows HTML to be fetched. If deploying in a subdirectory, adapt the robots.txt paths and place robots.txt at the domain root.
The contact email is revealed only on click and is not stored as a literal email address or mailto link in the initial HTML. This is obfuscation, not secrecy: scripts and determined scrapers can reconstruct it.
Noindex cannot control the public GitHub repository, previous copies, or third-party caches.
