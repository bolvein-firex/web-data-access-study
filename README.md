# What it takes to get data from 172 major websites

For each of 172 websites people commonly want data from (Amazon, LinkedIn, Zillow, Indeed, Google Maps and the
rest), this dataset records whether there is an official API anyone can use, what its robots.txt says to crawlers,
which AI crawlers it names, and whether it answered one plain HTTPS request for two public files. Facts read
9 November 2026 to 30 December 2026; last change 30 December 2026.

It is the data behind **[scraperfinder.com/what-it-takes](https://scraperfinder.com/what-it-takes/)**, released under
CC BY 4.0 with the script that draws the charts below.

## The short version

- **39 of 172 (23%) offer a public official API.** The rest limit theirs to approved
  uses (47), keep it for partners (36), have none (45) or retired it (5).
- **59 (34%) refused a plain request** for their robots.txt or their terms page.
  22 of them refused the robots.txt itself, 21 with a 403: the file written for robots, withheld from a robot.
- **18 robots.txt files disallow every path** for crawlers without their own rules: Baidu, Facebook, Google News, IMDb, LinkedIn, LinkedIn Ad Library, LinkedIn Jobs, Meta Ad Library, Naver, Pinterest, Quora, Realtor.com, Reddit, TikTok Ads Library, Trustpilot, X (Twitter), Yelp, ZipRecruiter.
- **70 of the 134 robots.txt files read name AI crawlers.** GPTBot (49) and ClaudeBot (46) are named most;
  6 files name GPTBot but not ClaudeBot, 3 the reverse. Snapchat names the most: 25.
- **14 websites have no public API and a robots.txt that disallows every path:** Facebook, Google News, IMDb, LinkedIn, LinkedIn Ad Library, LinkedIn Jobs, Meta Ad Library, Naver, Quora, Realtor.com, Reddit, TikTok Ads Library, Trustpilot, ZipRecruiter.

![Official API status of 172 major websites](charts/official-api.svg)

## Websites without an open API screen scripts more often

Split by API status, the websites with no API at all refused the plain request 21 times out of 45
(47%), against 7 of 39 (18%) for websites with a public API: 2.6 times the rate.
The groups are small and the request is a single one, so read it as a tendency, not a law. It fits what anyone who
has tried to collect data has seen: the websites that offer no front door are also the ones guarding the side door.

![Share of websites refusing a plain request, by official API status](charts/refused-by-api.svg)

## Who names AI crawlers

![AI crawlers named in robots.txt](charts/ai-crawlers-named.svg)

Naming a crawler usually means keeping it out, but not always: some files name one only to allow it or to slow it
down. The per-website pages quote the actual rules.

## By kind of website

| Kind of website | Websites | Public API | No API | robots.txt disallows every path | Refused a plain request | Name AI crawlers |
|---|---:|---:|---:|---:|---:|---:|
| Ecommerce | 36 | 4 | 9 | 0 | 14 | 7 |
| Jobs | 20 | 6 | 8 | 1 | 8 | 9 |
| Real estate | 13 | 0 | 9 | 1 | 7 | 3 |
| Social network | 10 | 3 | 1 | 4 | 3 | 5 |
| Travel | 10 | 0 | 1 | 0 | 5 | 6 |
| Sports and gaming | 6 | 1 | 3 | 0 | 2 | 2 |
| Local and place data | 5 | 3 | 0 | 0 | 0 | 2 |
| News and publishing | 5 | 1 | 2 | 1 | 1 | 3 |
| Video | 5 | 3 | 0 | 0 | 0 | 3 |
| Ads and transparency | 4 | 0 | 2 | 3 | 1 | 2 |
| Finance and markets | 4 | 2 | 1 | 0 | 2 | 1 |
| Media and entertainment | 4 | 0 | 0 | 1 | 0 | 4 |
| Research and reference | 4 | 3 | 1 | 0 | 0 | 0 |
| Search results | 4 | 1 | 0 | 1 | 0 | 1 |
| SEO and web analytics | 4 | 1 | 0 | 0 | 1 | 1 |
| Other | 38 | 11 | 8 | 6 | 15 | 21 |

"Other" groups kinds with fewer than four websites.

## Files

| File | What it holds |
|---|---|
| [`data/what-it-takes.csv`](data/what-it-takes.csv) | one row per website: `website`, `domain`, `category`, `official_api`, `official_api_name`, `official_api_checked`, `robots_txt_plain_request`, `robots_txt_http_status`, `robots_rule_for_unnamed_crawlers`, `robots_disallow_rules`, `robots_crawl_delay_s`, `robots_ai_crawlers_named`, `robots_checked`, `terms_plain_request`, `terms_http_status`, `terms_clause_quoted`, `terms_checked`, `court_cases`, `open_source_repos`, `open_source_top_stars`, `page`, `licence` |
| [`data/what-it-takes.json`](data/what-it-takes.json) | the same facts per website with their source URLs, plus totals, AI-crawler counts and the per-kind table |
| [`charts/`](charts) | the charts on this page, as SVG |
| [`scripts/build.py`](scripts/build.py) | downloads the current files (`--fetch`) and rebuilds the charts and this README; standard-library Python |

## Method

- **Official API:** the website's own developer documentation and pricing pages, each source dated. Public means
  anyone can sign up and call it; limited means approval, a paid tier or a narrow scope; partner means contracts only.
- **robots.txt:** fetched from the website (or its www host) with one HTTPS request a week. The rules counted are the
  ones under `User-agent: *`; an AI crawler counts when a group names it.
- **Plain request:** the HTTP status of that robots.txt request and of one request for the terms page, sent with an
  ordinary browser user-agent string but no browser, no cookies and no retries. 404 counts as not found, a timeout as
  no answer, any other 4xx or 5xx as refused.
- **Court cases:** a curated list of decided or settled cases about collecting that website's data, each with a source.
- **Open-source scrapers:** public GitHub repositories whose name carries the website and whose description says they
  scrape, crawl, download or export it; archived ones are left out.

## What this does not measure

Whether a page needs a real browser, shows CAPTCHAs, rate-limits, sits behind a login or blocks IP ranges. One plain
request answers none of that, and nothing was sent to these websites beyond those two files. A refusal says the
website screens automated traffic at its front door; an answer says nothing about its search or product pages.
robots.txt is a crawling convention and the terms page is the contract. This is general information, not legal advice.

## Licence and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [`LICENSE`](LICENSE)): reuse it for anything, with a
credit and a link to https://scraperfinder.com/what-it-takes/

> Scraper Finder (2026). What it takes to get data from 172 major websites: official APIs, robots.txt rules and
> plain-request answers. Updated 30 December 2026. https://scraperfinder.com/what-it-takes/

Published by [Scraper Finder](https://scraperfinder.com), which maps the routes to each website's data (official API,
hosted tools, open source). The robots.txt files, terms pages and repositories are read again every week and this
repository follows the study. Spotted a wrong fact? Open an issue with the source.
