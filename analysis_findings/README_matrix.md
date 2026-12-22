# Homepage-only vs. deep crawl: what each one captures

This matrix compares what `university_site_features.py` captures in **homepage-only mode** (`--home-only`, the crawl already run) with what it captures in **deep mode** (the default multi-page crawl: up to 25 pages, robots.txt, sitemap, CSS and broken-link checks). For each piece of information it lists the red flags in `build_stats_sheet_2.py` that use it, and what the data does and does not tell you.

It describes the code as it stands now (crawler before the v2 changes in `SCRIPT_CHANGE_SPEC.md`). Where the spec would change a row, the spec item is named (for example C01).

> **This supersedes the "Captured / Not captured" list in the main `README.md`.** That list says home-only mode captures copyright year and email domains. It does not: both are parsed from the homepage but never written to the output (spec C01). It also lists phone, PDF and accreditor-link counts as "not captured", but home-only mode does capture them, from the homepage only.

## Key points

- **Domain-level data is the same in both modes.** Reachability, TLS certificate, WHOIS and TLD come from lookups, not page crawling. A deep crawl adds nothing here.
- **The deep crawl turns on 2 more flags:** *Stale copyright* and *Free or off-domain contact email*. Up to 10 of the 18 flags can run on home-only output, and up to 12 on deep output. Neither flag needs a deep crawl. Home-only mode already parses the data and just doesn't save it (C01).
- **The deep crawl changes what 4 flags mean.** *Thin homepage* becomes "thin pages on average". *No phone or street address* looks across the whole site, not just the homepage. *Shared tracker* and *Shared template* match on interior pages as well as the homepage.
- **Homepage-only data is biased in a known direction.** It overstates "absence" signals (no phone or address, no accreditor links, few PDFs), because that content usually sits on interior pages. It understates "sharing" signals, because trackers and templates on interior pages are never seen.
- **6 flags run in neither mode today.** 5 of them only need the homepage, so a v2 home-only re-run would turn them on without a deep crawl. Only *Missing required disclosures* truly needs a deep crawl.

## How to read the matrix

| Value | Meaning |
|---|---|
| **Yes** | Captured |
| **Homepage only** | Captured, but from the landing page alone |
| **Site-wide** | Summed, averaged or combined across all crawled pages (up to 25) |
| **Not saved** | The crawler parses it from the homepage but does not write it to the output. It can be fixed without extra requests (spec C01). |
| **No** | Not captured |

The **Flags** column uses the flag column names in `institution_flags.csv`. A "—" means no red flag uses the field. The field may still feed the anomaly score, the charts or the clusters, as noted.

---

## 1. Data matrix

### A. Reachability and domain-level data (the same in both modes)

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| Landing status and crawl error (`crawl_error`, `landing_status_code`) | **Yes.** One GET; robots.txt is ignored. | **Yes**, but robots.txt is read first. If it disallows the homepage, the row says "no HTML pages retrieved" with no status code. | `flag_unreachable` | Home-only is the cleaner reachability test. In deep mode a robots.txt block is classed as an unclassified error, so the flag is left **unchecked** rather than raised. 401/403/429/503 count as "alive but blocking" in both modes, and deep mode's 10–25+ requests per site make 403/429 more likely. |
| HTTPS redirect (`https_redirect`) | **Yes** | **Yes** | — | Records only whether the final URL is HTTPS. The final URL itself is not saved, so redirects to another domain can't be detected (see section G). |
| TLS certificate (`ssl_ok`, `ssl_issuer_org`, `ssl_org_validated`, `ssl_days_to_expiry`, `ssl_cert_error`, `ssl_bypass_used`) | **Yes** | **Yes.** It's the same separate handshake, not a page fetch. | `flag_ssl_problem` | Identical in both modes. With `--insecure`, issuer and expiry come back empty and `ssl_org_validated` reads False for every site (C02), so don't read OV/DV status from an insecure run. `ssl_bypass_used = 1` raises the flag by itself. These fields are erased on rows where the crawl failed (C03), so the flag is unchecked there. |
| WHOIS (`domain_age_days`, `whois_registrant_org`, `whois_privacy_protected`) | **Yes** (needs `python-whois`) | **Yes** (same lookup) | `flag_young_domain`, `flag_whois_proxy` | Identical in both modes. These fields are erased on failed rows (C03), so dead sites, where domain age matters most, have none. `whois_privacy_protected` includes default GDPR redaction and mostly reflects the TLD. The proxy flag uses the registrant organization instead. |
| TLD and registered domain (`tld`, `registered_domain`) | **Yes** (from the URL) | **Yes** | `flag_named_univ_not_edu` (needs `--institutions` for names) | Needs no crawl at all. The flag only runs when an institutions file supplies school names. |

### B. Page content volume

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| Words (`word_count` → `total_words`, `avg_words_per_page`) | **Homepage only** | **Site-wide** (total and per-page average) | `flag_thin_homepage`; anomaly score; words-vs-enrollment chart | **Different measures.** Home-only measures the homepage; deep measures the average crawled page. The flag compares each school with its peer group, so cut-offs from one mode don't carry over to the other. Pages built with JavaScript look nearly empty in both modes (the crawler does not run JavaScript), and the stats script leaves text-based flags unchecked for them. |
| Links (`a_tag_count`, `internal_link_count`, `external_link_count` → `total_*`) | **Homepage only** | **Site-wide** | — (anomaly score, JavaScript-page check) | Compare per-page rates only. Deep totals grow with pages crawled and act as a site-size proxy, which confuses *small* with *fraudulent*. |
| Images and alt text (`img_count`, `img_alt_coverage`) | **Homepage only** | **Site-wide** | — (anomaly score) | Homepage alt-text coverage reflects one page's design. The deep value is a site-wide measure of accessibility and care. |
| Page size and text-to-HTML ratio (`html_bytes`, `text_to_html_ratio`) | **Homepage only** | **Site-wide** | — (JavaScript-page check, anomaly score) | A page of 20 KB or more with under 50 words and under 5 links is marked as a possible JavaScript-built page and sent to `recrawl_candidates.csv`. |
| PDF links (`pdf_link_count`) | **Homepage only** | **Site-wide** | — | Catalogs, handbooks and forms sit on interior pages, so homepage counts are near zero for most schools and say little. The deep count, plus the sitemap PDF count, is the meaningful measure. |
| Links to accreditors and .gov (`trusted_link_count` → `trusted_outbound_links`) | **Homepage only** | **Site-wide** | — (anomaly score) | Accreditation links usually sit on an About or Accreditation page. A missing link on the homepage is weak evidence. A missing link across 25 pages is stronger. |
| Own subdomains linked (`num_subdomains_seen`) | **Homepage only** | **Site-wide** | — (anomaly score) | Homepage navigation usually shows the main subdomains. Deep mode finds more. A low count is more telling from a deep crawl. |

### C. Contact details and legitimacy signals

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| Phone numbers (`phone_number_hits`) | **Homepage only** | **Site-wide** | `flag_no_physical_presence` | Home-only raises the flag whenever the homepage alone shows no phone number and no street address. Schools that keep these on a Contact page become **false positives**. The deep crawl cuts these down, so treat a home-only hit as "check this", not as evidence. Only US-format numbers are matched. |
| Street address (`has_street_address`) | **Homepage only** | **Site-wide** (any page) | `flag_no_physical_presence` | Needs both a US street pattern and a ZIP code. Foreign campuses read as "no address" in both modes. |
| mailto links (`mailto_count`, `mailto_on_domain_ratio`) | `mailto_count`: **Yes**. Ratio: **Not saved** (C01). | **Yes**, site-wide | `flag_free_or_offdomain_email` | The flag does not run on home-only output. Deep data shows whether contact addresses are on the school's own domain. |
| Free-mail addresses (`free_email_hits`) | **Not saved.** Hard-coded to 0. | **Yes**, site-wide | `flag_free_or_offdomain_email` | A `free_email_hits` of 0 in home-only output, or in a model matrix built from it, **means nothing**. The stats script ignores it for home-only data. Gmail or Yahoo admissions contacts are a classic diploma-mill sign, so this is one of the more useful fields to restore. |
| Copyright year (`max_copyright_year`, `min_copyright_year`) | **Not saved.** Parsed, never written (C01). | **Yes** (newest and oldest year across pages) | `flag_stale_copyright` (not counted toward completeness) | The flag does not run on home-only output. Footers usually repeat on every page, so the deep "newest year" is about what the homepage shows. The deep crawl also gives the year span, a rough sign of how long the site has been kept up. |

### D. Template, site builder and metadata

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| DOM structure hash (`structure_hash` / `structure_hashes`) | **Homepage only** (one hash) | **Site-wide** (one hash per page) | `flag_shared_template` | Home-only matches unrelated owners whose homepage skeletons are identical: a strong but narrow signal. The crawler's own `max_structure_similarity_other_site` is always 0 in home-only output (C04), but the stats script recomputes it. Deep mode compares many more hashes, so it finds more matches, including generic CMS pages (search, 404, news lists). Check `excluded_shared_keys.csv` and the cluster files before acting on a deep match. |
| Site builder, CSS framework, meta generator (`site_builders_detected`, `uses_site_builder`, `css_frameworks`, `meta_generators`) | **Homepage only** | **Site-wide** (any page) | `flag_consumer_builder` (Wix, Squarespace, Weebly, GoDaddy; WordPress alone is not counted) | Builders are usually site-wide, so the homepage catches most of them. Deep mode can also catch a builder-made sub-site (such as a Wix admissions page), which may not reflect the main site. |
| Metadata (`pct_pages_meta_description`, `pct_pages_og_tags`, `pct_pages_canonical`, `has_favicon`, `has_edu_schema_markup`) | **Homepage only** (0 or 1) | **Site-wide** (share of pages, 0–1) | — (metadata index, anomaly score) | The raw values have different scales (0/1 vs. a share). The stats script's metadata index counts any value above 0 as present, so the index is roughly comparable across modes but the raw columns are not. |
| Inline styles and stylesheet count (`avg_inline_styles_per_page`, `num_stylesheets_landing`) | **Not saved** (C01) | **Yes** | — | A page-builder signal. Descriptive only today. |
| Response headers (`server_headers`, `has_last_modified_header`) | **Not saved** (C01; the homepage response has them) | **Yes** | — | Shows the hosting stack and whether pages report a last-modified date. Descriptive only. |

### E. Trackers and cross-site clustering

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| Tracker IDs (`ga_ua_ids`, `ga4_ids`, `gtm_ids`, `fb_pixel_ids`) | **Homepage only** | **Site-wide** (all IDs found on any page) | `flag_shared_tracker`; `has_fb_pixel` | One ID shared by unrelated owners is among the strongest fraud-network signals in either mode. Most tags are site-wide, so the homepage catches most IDs. Deep mode also catches IDs on campaign and recruitment pages, where ad pixels often sit. The crawler's own `n_sites_sharing_tracker_id` is unreliable (C04), so the stats script recomputes it by domain and drops placeholder IDs such as `G-XXXXXXXX`. |
| CSS file hashes (`css_content_hashes` → `n_sites_sharing_css_file`) | **No** | **Yes** (up to 5 CSS files per site) | — (`clusters_css_file.csv`; not a scored flag) | A sign of reused templates. Shared theme and CDN stylesheets are common, so check the excluded keys. In home-only output, `n_sites_sharing_css_file = 0` means "not checked". |

### F. Site-wide structure (deep crawl only)

None of these feed a red flag in `build_stats_sheet_2.py` today. They're available for manual review and for modeling through `model_matrix.csv`.

| Information (crawler fields) | Homepage-only crawl | Deep crawl | Flags | Implication |
|---|---|---|---|---|
| Pages crawled and robots.txt blocks (`pages_crawled`, `robots_blocked_count`) | Always 1 | **Yes** (up to the page cap) | — | A rough site-size proxy, with the same small-vs-fraudulent confusion. A low count can mean robots.txt blocking, JavaScript navigation or a genuinely small site, so check `robots_blocked_count`. |
| Page template variety (`unique_dom_structures`, `dom_structure_diversity`) | **No** | **Yes** | — | Near 0 means one cloned template on every page. It's undefined for very small crawls (the model matrix blanks it under 3 pages). |
| Repeated text (`boilerplate_ratio`) | **No** | **Yes** (3+ pages) | — | High values mean the same text recurs across pages, typical of thin template sites. |
| Broken internal links (`broken_link_rate_sampled`) | **No** | **Yes** (10 links sampled) | — | A sign of upkeep, but noisy with at most 10 links checked. Blank when no links were sampled. |
| Sitemap inventory (`sitemap_found`, `sitemap_url_count`, depth, top-level folders, `sitemap_pdf_count`, `sitemap_expected_sections`, lastmod dates) | **No** | **Yes** | — | Gives true site size, not capped at 25 pages, and shows whether expected sections exist (admissions, registrar, catalog, financial aid, ...). Many legitimate sites have no sitemap, so a missing one is not evidence alone. It needs only robots.txt and sitemap requests, not page crawling, so it could be added to a light run. |
| Crawl truncated (`crawl_censored`) | **No** | **Yes** | — | True means the 25-page cap cut the crawl short and the site-wide totals understate the site. |

### G. Not captured in either mode today (needs the v2 crawler)

| Information | Where it would come from | Homepage-level? | Flags | Implication |
|---|---|---|---|---|
| Final URL and redirect chain | C07 | Yes, no extra requests | `flag_redirect_off_domain` | Catches schools whose URL on record now forwards to another business. |
| Parked, placeholder or default server page; DNS | C10, C11 | Yes (plus DNS lookups) | `flag_parked_or_placeholder` | Separates "closed" from "live but empty". Today these show up as reachable thin pages. |
| WHOIS expiry date | C12 | Lookup only | `flag_domain_expiring` | An early sign that a school is about to lose its domain. |
| Accreditation link claims | C16 (homepage), C25 (deep) | Yes, with more from a deep crawl | `flag_unrecognized_accreditor` | Catches links to accreditation mills. Strongest when the deep crawl reaches the Accreditation page. |
| Phone numbers, emails, addresses, certificate and page fingerprints, social profiles | C02, C15, C18, C19 | Yes | `flag_shared_contact_or_infra` | Links schools that share an operator even when trackers and templates differ. |
| Required federal disclosures (consumer information, annual security report, net price calculator) | C24 | **No, deep crawl only** | `flag_missing_required_disclosures` | The only flag that truly needs a deep crawl. It applies to Title IV schools only, and the net price calculator caveat applies. |
| Error categories and bot-protection detection | C08 | Yes | (improves `flag_unreachable`) | Today the stats script infers error categories from error text. Native categories cut the number of "Unclassified error" rows. |

---

## 2. Flags at a glance

Which of the 18 flags can run on each crawl's output, with the crawler as it stands now.

| Flag | Homepage-only | Deep crawl | Change from homepage to deep |
|---|---|---|---|
| `flag_unreachable` | Runs | Runs | Robots.txt blocks become unchecked rows |
| `flag_young_domain` | Runs | Runs | None |
| `flag_whois_proxy` | Runs | Runs | None |
| `flag_named_univ_not_edu` | Runs (with `--institutions`) | Runs (with `--institutions`) | None |
| `flag_ssl_problem` | Runs | Runs | None |
| `flag_consumer_builder` | Runs | Runs | Slightly more positives (sub-sites) |
| `flag_thin_homepage` | Runs | Runs | **Different measure** (homepage → average page) |
| `flag_no_physical_presence` | Runs | Runs | **Fewer false positives** |
| `flag_shared_tracker` | Runs | Runs | More matches (interior-page IDs) |
| `flag_shared_template` | Runs | Runs | More matches, including generic CMS pages |
| `flag_stale_copyright` | **Does not run** (not saved) | Runs | Turned on (fixable on homepage, C01) |
| `flag_free_or_offdomain_email` | **Does not run** (not saved) | Runs | Turned on (fixable on homepage, C01) |
| `flag_redirect_off_domain` | Does not run | Does not run | Needs v2 (homepage-level) |
| `flag_parked_or_placeholder` | Does not run | Does not run | Needs v2 (homepage-level) |
| `flag_domain_expiring` | Does not run | Does not run | Needs v2 (lookup) |
| `flag_unrecognized_accreditor` | Does not run | Does not run | Needs v2 (homepage; better with deep) |
| `flag_shared_contact_or_infra` | Does not run | Does not run | Needs v2 (homepage-level) |
| `flag_missing_required_disclosures` | Does not run | Does not run | Needs v2 **deep** crawl |

"Runs" means the flag can run when the input data is present. For example, the WHOIS flags need `python-whois` to have returned values.

---

## 3. What this means for the analysis

1. **Don't compare scores or tiers across modes, and don't mix modes in one stats run.** The deep crawl can raise up to 12 flags; home-only can raise up to 10. A school can reach High (3+ flags) more easily on deep data. *Thin homepage* also measures something different, and peer cut-offs computed over a mixed file are meaningless. Run `build_stats_sheet_2.py` separately on the home-only file and on the deep file.
2. **Read home-only flags with their bias in mind.** *No phone or street address* over-fires, so confirm before citing it. *Shared tracker* and *Shared template* under-fire, so a 0 means "not seen on the homepage", not "not shared".
3. **A home-only "Low" covers only the flags that ran.** `data_completeness_pct` and `max_possible_score` count only the flags that could run on the file. A Low tier from home-only data means "low on up to 10 checks", not "low on all 18". Flags that never ran are not listed in `flags_not_checked`, so say which flags were in scope (`flag_definitions.csv`) whenever you quote tiers.
4. **Use the deep crawl on the shortlist, not on everyone.** `deep_dive_candidates.csv` already holds reachable candidates in crawler-ready format. Sites that blocked the single homepage request are unlikely to allow 10–25+ more. Check those through `verify_status_candidates.csv` instead.
5. **Some "deep-only" data is cheap to get.** Copyright year, free-mail and on-domain email, response headers and inline-style counts need no extra requests (C01). The sitemap inventory needs only a few non-page requests. Five of the six missing flags are homepage-level (section G). A v2 home-only re-run would close most of the gap at home-only cost.
6. **Failed rows lose their WHOIS and certificate data in both modes** until C03 is applied. Domain age and certificate problems are therefore unchecked for exactly the dead or broken sites where they would be most telling.
