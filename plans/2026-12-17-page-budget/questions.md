# Page budget by rank and links: questions

## Q1. Links between sites in the share of a site (D1)

D1 divides the budget by rank and by the number of other sites linking to a site. Every crawled site has a rank from Common Crawl's host ranks, which are computed from links between sites over Common Crawl's whole web graph; the own crawl sees a small part of that graph. Sites without a rank are crawled only when the owner adds them or a ranked site redirects to them.

- A. Share by rank alone in this change; links between sites enter the share when sites outside the host ranks are crawled. Same result for every site crawled today, less code.
- B. Share by rank and by the own count of linking sites now. Shares change little, as the own count covers a small part of what the rank already measures.

Recommendation: A.

## Q2. Sitemaps (D2)

D2 makes the URLs of a site's sitemaps candidates. Order (R2) ranks candidates by the number of linking sites and then by depth; a sitemap gives neither, so its URLs would rank with the links of the home page. A sitemap can list hundreds of thousands of URLs and has to be fetched within the site's request interval.

- A. Sitemaps in a later change, after the order by linking sites is measured on the owner's searches. This change fetches no sitemaps.
- B. Sitemaps in this change: robots.txt `Sitemap:` lines and `/sitemap.xml`, gzip and sitemap indexes, URLs as candidates at depth 1, up to the candidate limit.

Recommendation: A.
