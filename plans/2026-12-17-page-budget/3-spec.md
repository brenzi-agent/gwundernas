# Page budget by rank and links: specification

Sitemaps (Q2) and the own count of linking sites in a site's share (Q1) are left out, as their questions recommend.

## 1. Types

```rust
pub struct CrawlConfig {
    pub page_budget: u64,
    …
}
```

`page_budget` replaces `pages_per_host`; default 100,000,000.

## 2. State machines

The share of a host, in pages:

```
weight(rank) = 10 ^ ((1 - 1 / rank) / 2)
pages(rank)  = max(1, floor(page_budget * weight(rank) / max(total, weight(rank))))
total        = sum of weight(rank) over the hosts that are not Excluded,
               measured at most every 10 minutes
```

`weight` is position^-½ for the harmonic centrality position from which the seed derived the rank (`rank = 1 / (1 + log10(position))`).

Order of a host's URLs that are not Skipped:

```
depth > 0, referrers descending, depth, url
```

`referrers` is the number of other hosts with a fetched page that links to the URL. The first `pages(rank)` URLs of the order are admitted; the first `4 * pages(rank)` are kept.

URL states, changed rows only:

| state | event | next state |
|---|---|---|
| Fetched, Failed | behind the host's first `pages` URLs at the start of a session | Queued, `status` NULL, `next_fetch = 0`; `Delete` to the index |
| Queued | behind the host's first `4 * pages` URLs at the end of a session | row deleted |
| (none) | a fetched page of another host links to it, and its host is in `hosts` and not Excluded | Queued, depth 1 |

Crawl session of one worker, changed lines marked `*`:

```
loop:
  host = next from a batch of up to 1,000 due hosts, highest rank first, not claimed
  claim host
  robots = cached robots.txt of host, refreshed after 24 h
  delay = max(config.host_delay, robots crawl-delay capped at 60 s)
* pages = pages(rank of host)
* evict the Fetched and Failed URLs of host behind its first pages URLs
* if host has no URL of depth 0: queue root of the first scheme
* for up to session_pages of the host's first pages URLs, Queued, Fetched or Failed, next_fetch <= now, in order:
    if robots disallows url: Skipped; continue
    turn = the host's turn
    turn more than delay away: next session at the turn; end the session
    claim the turn; wait for it, or stop
    response = GET url, through the resolver that returns public addresses of address_family only
    the host's turn = delay after the response, or the end of a back-off
    page = parse(response), on a blocking thread, at most one parse per CPU
    apply URL and host transitions
*   queue same-host links while depth < max_depth
    count links to other hosts in host_links
*   collect the URLs of links to other hosts
* add a referrer of each collected URL: (URL, host)
* delete the Queued URLs of host behind its first 4 * pages URLs
* schedule host: next session at the earliest next_fetch of its first pages URLs that are Queued, Fetched or Failed,
*   at least delay after the last request; without such URLs, at now + recrawl_days
  release host
```

Adding referrers, in one transaction:

```
for url in collected, host_key(url) = target:
  if target is in hosts and not Excluded and (url, source) is not in url_referrers:
    insert (url, source) into url_referrers
    insert url into urls (target, depth 1, Queued) unless present
    referrers of url = rows of url in url_referrers
```

## 5. Database

Migration at `Store::open`, by `PRAGMA user_version`:

```sql
-- user_version 0 → 1
ALTER TABLE urls ADD COLUMN referrers INTEGER NOT NULL DEFAULT 0;
CREATE TABLE url_referrers (
  url TEXT NOT NULL,
  source TEXT NOT NULL,
  PRIMARY KEY (url, source)
) WITHOUT ROWID;
DROP INDEX urls_due;
CREATE INDEX urls_order ON urls (host, depth > 0, referrers DESC, depth, url);
PRAGMA user_version = 1;
```

A new state file is created with the first version's schema and migrated the same way. Existing URLs start with 0 referrers; the first recrawl period collects them. Building `urls_order` reads every URL row once at the first start.

## 6. Changes by module

| module | change |
|---|---|
| `config.rs` | `page_budget` replaces `pages_per_host` |
| `store.rs` | migration; `ranks` of hosts not Excluded through the read-only connection; `evict`, `due_urls`, `prune`, `schedule_host` over the order and a number of pages; `queue_urls` without a limit; `has_root`; `add_referrers` |
| `crawl.rs` | `weight`, the measured total and `pages`; session as in section 2; links to other hosts collected as URLs |
| `README.md`, `gwundernas.example.toml` | `page_budget` and the crawler's description |

## 7. Tests

| rule | tests |
|---|---|
| R1 | `crawl::shares_grow_with_rank_and_fill_the_budget` |
| R2 | `store::orders_root_then_referrers_then_depth`; `crawl` integration: `admits_a_page_that_another_site_links_to` |
| R3 | `store::evicts_fetched_urls_behind_the_share`; `store::keeps_candidates_up_to_four_shares`; `store::schedules_by_admitted_urls_only`; `crawl` integration: `stops_at_the_page_budget` |
| R4 | `store::skipped_urls_take_no_place`; `crawl` integration: `fills_the_place_of_a_skipped_page` |
| R5 | `store::counts_each_linking_host_once` |
| migration | `store::migrates_the_first_schema` |

## 8. Order of work

1. gwundernas: this change.
2. chesa-ansible: `gwundernas_commit` of its merge, and `page_budget` in place of `pages_per_host`: 30,000,000 for 64 workers, from the measured 12 pages a second over 30 days.
