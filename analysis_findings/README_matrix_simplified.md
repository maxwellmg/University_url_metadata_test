# School website screening: what we collect today and what we could collect next

We use an automated tool to visit each school's website and record facts about it: whether it works, how it is built, and what it shows. The tool does not read the content for meaning. It looks for patterns that legitimate schools and fraudulent ones tend to show differently.

**The first run visited only each school's homepage**, one visit per site. That kept it fast and unlikely to be blocked, but it leaves out anything that sits deeper in a website.

Two kinds of future run could fill that gap:

- **Deeper run:** visits up to 25 pages on each website and reads the site map, the list of pages a website publishes about itself. It takes longer and makes more visits per site, so it is best used on a shortlist of schools the first run flagged.
- **Improved homepage run:** still one homepage visit per site, but it records more of what is on that page and runs a few extra background checks. It is quick enough to cover every school.

> **A warning sign is a reason to look closer, not proof of fraud.** Each one is checked against similar schools, and a school is ranked by how many warning signs it shows at once.

---

## 1. What the homepage-only run captured

| What we collect | What it can show | Keep in mind |
|---|---|---|
| **Whether the website works** | **The school's listed website is broken:** the site is down, the address doesn't exist, or the page returns an error. It also separates sites that work from sites that block automated visitors. | A site that blocks automated visitors is still running. It is not counted as broken. |
| **Security certificate** (the padlock in the browser) | **The website has a security certificate problem:** the certificate is missing, expired, or not valid. | This information is lost for sites that failed to load. The improved run would keep it. |
| **Domain registration record** (when the website address was registered, and by whom) | **The website address was registered recently**, less than 3 years ago. **The owner is hidden behind a paid privacy service.** | Depends on public registry records, which aren't always available. This is also lost for sites that failed to load. |
| **Website address ending** (.edu, .com, .org, ...) | **The school calls itself a university or college but doesn't use a .edu address.** | Needs the list of official school names alongside the crawl results. |
| **Amount of text on the homepage** | **The homepage has far less text than similar schools have.** It can also be compared with enrollment: a large school with a tiny homepage stands out. | Some websites built with modern tools look empty to our tool. These are set aside for a re-check instead of being flagged. |
| **Links on the homepage** (a-tags: all links, links within the school's own site, and links to other sites) | Part of an overall **"unusual compared with similar schools"** score. | It covers one page only, so it says little about the size of the whole site. |
| **Images, and whether they have text descriptions** | Part of the "unusual compared with similar schools" score. Image descriptions also hint at how much care went into the site. | One page only. |
| **Page size, and how much of the page is text vs. code** | Points to pages our tool may not have read properly, so they can be re-checked. | Used to check data quality. It is not a warning sign by itself. |
| **Links to accreditors and government (.gov) sites** | Part of the "unusual compared with similar schools" score. | Schools usually put accreditation links on an "About" page, not the homepage. A missing link here is weak evidence. |
| **Links to PDF documents** | Recorded for reference. | Catalogs and handbooks are rarely linked from the homepage, so most schools show close to zero. |
| **Phone number and street address** | **There is no phone number or street address on the homepage.** | Many legitimate schools list these only on a "Contact" page, so this sign raises false alarms. Confirm before relying on it. Only U.S. formats are recognized. |
| **Number of email links** | Recorded for reference. | The run counted email links but did not save whether they use the school's own address or a Gmail or Yahoo account. |
| **Website builder** (Wix, Squarespace, Weebly, GoDaddy) | **The site is built with a consumer website builder**, which established institutions rarely use. | WordPress is not counted, because many legitimate schools use it. |
| **Page layout fingerprint** | **The homepage layout is identical to an unrelated school's**, which can mean both sites come from the same operator. | Covers the homepage layout only. |
| **Tracking codes** (Google Analytics, Meta/Facebook advertising pixel) | **The school shares a tracking code with an unrelated school.** This is one of the strongest signs that two websites are run by the same people. | Only codes on the homepage are seen. |
| **Basic page setup** (page description, social-media preview tags, site icon, "this is a school" label) | Part of a "how complete is the site's setup" score, used in the peer comparison. | Covers the homepage only. |

---

## 2. What a deeper or improved run would add

### Expanding what we already collect (deeper run)

These build on the homepage data in table 1. They give the same kind of information for the whole website (up to 25 pages), plus summary figures across those pages.

| What we would collect | What it would add |
|---|---|
| **Links across all visited pages** (a-tags) | Total links, average links per page, and the split between links within the school's own site and links to other sites, across the whole website. It shows how large and connected the site really is, not just how busy the homepage looks. |
| **Text across all visited pages** | Total and average words per page. **Pages across the site are thin compared with similar schools.** It also measures how much of the same text is copied from page to page, which is typical of thin template sites. |
| **Images and descriptions across all visited pages** | The share of images with text descriptions across the whole website, a fairer measure of care than one page. |
| **Accreditor and government links across the website** | **No links to recognized accreditors or government sites anywhere on the website.** This is much stronger evidence than a missing link on the homepage. |
| **PDF documents across the website and its site map** | The count of catalogs, handbooks, policies and forms. Real institutions publish many of these. |
| **Phone numbers and addresses across all visited pages** | **No phone number or street address anywhere on the website.** This removes most of the false alarms from the homepage-only check. |
| **Tracking codes on every visited page** | Catches codes on recruitment and advertising pages. That finds more cases of **sharing a tracking code with an unrelated school**. |
| **Page layouts across the website** | How many different page designs the site uses. **Every page uses the same template.** It also finds more layouts shared with unrelated schools. |
| **Design file fingerprints** (the files that control a site's look) | **The site shares design files with an unrelated school**, another sign of a common operator. |
| **Website size and structure** (page count, the school's own sub-sites such as library.school.edu, and the full page list from the site map) | The true size of the website, beyond the 25 pages visited, and how far it spreads across sub-sites. Real universities tend to have large, sprawling sites. |
| **Expected sections** | Whether the website has the sections a real school needs: admissions, registrar, catalog, financial aid, faculty, library, tuition. |
| **How recently pages were updated** | When pages were last changed, according to the site map. A site that hasn't changed in years may be abandoned. |
| **Broken links within the website** | The share of a sample of the site's internal links that lead nowhere, a sign of upkeep. |
| **Required federal disclosures** (consumer information, annual campus security report, net price calculator) | **The site is missing pages that federally aided schools must publish.** This applies only to schools in federal student aid programs. |

### New information (improved homepage run, also included in a deeper run)

These need only the homepage, so they could be collected for every school at the same low cost as the first run.

| What we would collect | What it would add |
|---|---|
| **Copyright year** | **The copyright year is 3 or more years old**, so the site may be abandoned. The first run read this but did not save it. |
| **Contact email addresses** | **The school uses Gmail, Yahoo or another outside email service instead of its own address**, a classic diploma-mill sign. The first run read this but did not save it. |
| **Where the website address leads** | **The listed website forwards to a different organization's site.** |
| **Parked or placeholder pages** | **The website is parked, for sale, or a "coming soon" page.** This separates schools that have closed from sites that are live but empty. |
| **Domain expiry date** | **The website address is about to expire**, an early sign that a school may be closing or abandoning its site. |
| **Accreditation claims** | **The site links to an accreditor that isn't officially recognized**, a possible accreditation mill. A deeper run makes this stronger by reaching the school's accreditation page. |
| **Shared contact details and hosting fingerprints** (phone numbers, emails, addresses, security certificates, identical page text, social-media accounts) | **The school shares contact details or hosting with an unrelated school.** This links schools run by the same operator even when their websites look different. |
| **Fuller records for sites that don't load** | Keeps the registration and certificate details even when a site is down, which is exactly when they matter most. It also records *why* a site failed, which separates broken sites from sites that block automated visitors. |

---

## What future use could look like

1. **Screen every school** with the improved homepage run. It adds most of the new warning signs at the same speed and low visibility as the first run.
2. **Look deeper at the shortlist.** Schools with several warning signs get a deeper run. That confirms or clears the homepage findings and adds whole-site checks such as required federal disclosures and expected sections.
3. **Review the results.** Schools linked by shared tracking codes, layouts or contact details are reviewed as a group, since they may share one operator.
