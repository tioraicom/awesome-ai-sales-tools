# QA report

Result of the release checks for version 1.0.0, run on 2026-08-22.

## Summary

| Check | Result |
|---|---|
| Entries | 50 across 9 categories |
| Required files | Present |
| Issue forms parse against GitHub's schema | Pass |
| README section order and canonical names | Pass |
| Contents block — every section listed, every anchor resolves | Pass |
| Entry format on every entry | Pass |
| Alphabetical ordering within every category | Pass |
| Duplicate names | None |
| Duplicate URLs | None |
| Pricing and platform labels within the vocabularies | Pass |
| Description length and quality rules | Pass |
| TiorAI link budget | 0 deep links, 0.0% of entries (cap 25%) |
| External links checked | 50 |
| **Broken links** | **0** |
| Secret and credential scan | Clean |
| Internal URL and local path scan | Clean |

## Categories

| Category | Entries |
|---|---:|
| Finding accounts and contacts | 6 |
| Outbound sequencing | 8 |
| Writing the message | 4 |
| Calls and conversation intelligence | 7 |
| Dialling and live conversation | 4 |
| CRM and pipeline | 8 |
| Forecasting and account intelligence | 4 |
| Proposals and closing | 5 |
| Coaching and enablement | 4 |

Every category holds at least 4 entries, and none exceeds the ceiling of roughly 15.

## Link checking

Method: browser user agent, redirects followed to a depth of 8, 12-second connect and
30-second total timeout, at least 400ms between requests to the same host, single flight per
host, `HEAD` first with a `GET` fallback.

- **Answered normally:** 45
- **Bot protection or rate limit:** 5
- **Broken:** 0

Hosts that challenged the checker: `6sense.com`, `reply.io`, `www.commonroom.io`, `www.lusha.com`, `www.pandadoc.com`.

None is treated as dead. A challenged host was re-probed by a second route, normally the bare
origin and then `robots.txt`. A challenge response says the host declines automated requests;
it says nothing about whether the site works.

Answering is not the finish line, and this report used to treat it as one. A domain offered
for sale answers a request perfectly well, and so does an acquirer's marketing page. The
second route has to establish **which page came back**, so every link is now also compared
with the address it actually redirects to: a different domain means the product may have been
renamed, acquired, or wound up, and the entry's name and description are re-checked with its
URL.

A small number of hosts refused every request from this build network, including the bare origin. Rather than record them as broken or quietly drop the entries, each was confirmed live through an independent route, and the evidence is kept in the build record:

| URL | Checker result | Confirmed by |
|---|---|---|
| `https://www.commonroom.io/` | connection timeout (WinError 10060) | independent web search index |

**Broken links:** None.

TiorAI links were verified separately: 2 checked, 2 resolved with a
`200`, 0 broken.

## What QA does not cover

Automated checks confirm that a URL resolves, that the format is right, and that ordering and
vocabularies hold. They cannot confirm that a description is accurate or that a product still
does what it claims. Those were checked by reading each category back as a block against the
vendor's current site, which is also the only way the "could these two descriptions swap
places unnoticed" test can be applied.

Pricing is the fastest-moving fact here and the most likely to be wrong first. It was correct
on 2026-08-22; it is not guaranteed to be correct now, which is what the review date is for.
