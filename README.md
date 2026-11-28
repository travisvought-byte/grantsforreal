# Grants for Real

A free guide to grant writing and grant funding, built from funders' own rules and public data, with a practice round. Home: https://grantsforreal.org/ (until that domain is registered and pointed here, the live copy is https://travisvought.com/grants/).

Built by `python3 tools/build.py`; edit that script, not the pages. GitHub Pages serves the repository root; `CNAME` holds the custom domain.

## Operational plan

### Problem
Small and new organizations lose grants for reasons unrelated to the quality of their work: lapsed status, slow registrations, misread criteria, budgets that don't match the narrative, and advice that is opinion passed off as rule.

### Information needed
1. What funders verify before reading: legal entity, IRS status, current 990s, state charity registration, SAM.gov.
2. What reviewers score: published criteria, merit review, risk review.
3. The money rules: allowable costs, indirect rates, audit and equipment thresholds, record retention.
4. Where opportunities are posted: federal, state (Ohio first), foundations, companies.
5. Who actually gives, and how much.
6. How groups without a 501(c)(3) take part (fiscal sponsorship).
7. Which common beliefs are false.

### Where it lives
| Need | Source |
|---|---|
| Federal rules | 2 CFR 200 (200.205, .206, .334, .403, .414, Appendix I), 2 CFR 25.200, EPA summary of the 2024 revision |
| Registration | Grants.gov organization registration and error pages, SAM.gov |
| IRS status | IRS automatic revocation, 990-N, Tax Exempt Organization Search, private foundation payout pages |
| Ohio | OBM Ohio Grants Partnership policy and job aid (grants.ohio.gov, OH\|ID, Ohio Pays), Ohio Attorney General charity registration |
| Who gives | Giving USA 2026 (2025 giving) |
| Who foundations fund | 990-PF grant lists via ProPublica Nonprofit Explorer; Candid search (free at 2,180+ locations) |
| Ethics | AFP Standard 21; Standards for Excellence |
| Scams | Grants.gov, FTC (March 2026), USAGov |
| Fiscal sponsorship | Nonprofit Law Blog (Takagi, 2025) |

Anything drawn from practitioner judgment instead of a rule or dataset is tagged "Field practice" on the page.

### Gaps
- State pages beyond Ohio (pattern documented on find.html).
- Published success rates by program or funder.
- Fiscal sponsor fee survey data.
- Ohio community foundations by county.
- Own domain: grantsforreal.org is not registered yet (checked November 28, 2026).

## Going live on grantsforreal.org
1. Register grantsforreal.org.
2. At the registrar's DNS, add the GitHub Pages records listed below.
3. In this repository's Settings > Pages, confirm the custom domain reads grantsforreal.org and tick Enforce HTTPS once the certificate is issued.
4. Replace the pages under travisvought.com/grants/ with redirects to the matching page here, and point the travisvought.com hub card at https://grantsforreal.org/.

### DNS records (from GitHub's custom-domain docs, read November 28, 2026)
| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | travisvought-byte.github.io |

GitHub recommends verifying the domain under your GitHub account's Settings > Pages before or right after pointing it, which blocks anyone else's repository from claiming it.
