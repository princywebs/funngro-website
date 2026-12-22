# Funngro Website Revamp — SEO Audit Report
**Prepared:** 22 December 2026  
**Scope:** Publicly indexed Funngro homepage, teen page and About page, plus the two-page redesign prototype in this submission.  
**Audit type:** Manual content/on-page review from publicly accessible page content. This is not a Lighthouse crawl, Search Console export, backlink audit or authenticated technical crawl.

## 1. Executive summary
Funngro's public site communicates its youth-and-brand marketplace proposition and includes dedicated teen and company information. The current public homepage and teen page contain substantial explanatory copy, calls to action, process information and FAQs. The redesign prototype structures this content into two focused pages:
- `index.html` — Teen landing page: opportunities, how it works, skills, growth path and FAQs.
- `company.html` — Company page: mission, platform participants, company snapshot and operating principles.

The prototype adds page-specific metadata, semantic page structure, responsive navigation, descriptive internal links and JSON-LD page markup. These are implementation improvements, not evidence of ranking gains.

## 2. Public-page observations
### Homepage
- The homepage positions Funngro around flexible opportunities with brands and describes work types such as brand promotion, content, referrals, sampling and surveys.
- The page presents platform scale figures including 70 lakh+ young Indians, 5,000+ brands and 1,000+ live projects. These are company-published claims and should be date-stamped and verified before reuse.
- The page provides a three-step onboarding summary and links to deeper teen information.

### Teen page
- The teen page uses a five-step journey: download/sign up, choose a campaign, complete the task, receive payout, and progress to larger opportunities.
- It contains earning-related claims, examples of task categories and FAQ content.
- Recommendation: keep eligibility, payout timing, task availability and earnings claims accurate, qualified and consistent with current terms. Avoid guaranteeing outcomes.

### About page
- The About page explains the company's purpose, founders, milestones and youth-powered operating model.
- Recommendation: maintain a clear About page with accurate founder/company details and links to official contact, safety and support information.

## 3. On-page SEO recommendations
| Area | Finding / action | Priority |
|---|---|---|
| Page titles | Use a unique, descriptive title for every page. Prototype titles distinguish Teen and About intent. | High |
| Meta descriptions | Write concise page-specific summaries that explain the page value proposition. | High |
| Heading hierarchy | Keep one descriptive H1 per page, followed by meaningful H2/H3 sections. | High |
| Search intent | Keep teen opportunity content separate from company/about content to avoid mixing user intents. | High |
| Internal links | Link between teen, company, official pages and relevant FAQs with descriptive anchor text. | Medium |
| Content quality | Explain eligibility, task steps, review process and terms clearly; qualify variable earnings and payout statements. | High |
| Structured data | Use valid WebPage/AboutPage JSON-LD only where it accurately describes the page. Validate before deployment. | Medium |
| Image SEO | Use descriptive filenames, useful alt text and appropriately sized modern image formats when real assets are added. | Medium |
| Canonical URLs | Confirm canonical targets match the final production URL structure; prototype currently points to existing Funngro URLs. | High |
| Social metadata | Add page-specific Open Graph title, description and URL. | Low |

## 4. Technical checks and deployment checklist
The following items require a live production crawl or access to hosting/Search Console and therefore are **not confirmed by this manual review**:
- Core Web Vitals (LCP, INP, CLS) and mobile performance.
- HTTP status codes, redirects, canonical conflicts and duplicate URLs.
- XML sitemap and robots.txt configuration.
- Indexability and rendered HTML for search crawlers.
- Image dimensions, compression, lazy loading and font loading.
- Broken links, crawl depth and internal-link coverage.
- Structured-data validation and rich-result eligibility.
- Search Console coverage, query performance and backlink profile.

Before deployment:
1. Replace concept labels and placeholder dashboard artwork with approved Funngro brand assets.
2. Confirm final URL paths; update canonical and Open Graph URLs to the actual deployed paths.
3. Confirm all claims, figures, eligibility and payout statements with Funngro's current official terms.
4. Add meaningful alt text to all informative images.
5. Test mobile layouts, keyboard navigation, contrast and form/link behavior.
6. Run Lighthouse/PageSpeed Insights and validate structured data.
7. Submit/verify the sitemap and inspect canonical/indexing status in Google Search Console.

## 5. Keyword and content mapping (proposed)
| Page | Primary topic | Supporting topics |
|---|---|---|
| Teen landing page | Funngro for teens | brand projects for teens, youth skill development, teen opportunities, how Funngro works |
| Company page | About Funngro | Funngro mission, company story, youth and brand collaboration |

These are content themes, not verified search-volume or ranking opportunities. Validate keyword demand and competition before committing to an SEO strategy.

## 6. Summary
The prototype addresses the brief with two responsive pages and foundational on-page SEO elements. A complete SEO score or claims about ranking improvement would require a technical crawl, Search Console data and performance testing on the deployed website. No such score is fabricated in this report.
