# Changelog

Versions follow `data/manifest.json`. Content changes that add chapters or roadmaps bump the
minor version; fixes bump the patch version.

## 1.2.0: running a software business, and region-specific chapters

- **Region-specific chapters.** A chapter about one country's or state's laws, taxes or institutions
  now carries a `region` (an ISO 3166 code). The build keeps regional chapters out of general paths,
  and the dashboard marks them with a 📍 badge and a note, and can hide them. See
  [data/SCHEMA.md](data/SCHEMA.md).
- **Two new general chapters:** Running a Software Services Business, and ERP Systems and
  Implementation.
- **Nine India chapters** (`IN`), plus one for Tamil Nadu (`IN-TN`): the Indian business
  environment; banking, payments and finance; company registration and compliance; income tax and
  TDS; GST; employment and the Labour Codes; contracts, consumers and getting paid; data protection,
  cyber law and telemarketing rules; doing business in Tamil Nadu.
- **New roadmap:** Founder in India (region `IN`).
- 30 new topics in existing chapters, mostly for services businesses: statements of work and the
  services contract stack, change control and client sign-off, retainers and maintenance contracts,
  founder agreements, win/loss analysis, SOPs and the Theory of Constraints.
- Now 16 disciplines, 1,877 chapters, 20,758 topics, 3,068 prerequisite links and 23 roadmaps.
  No existing id changed.

## 1.1.0: mind, body and business

- Five new disciplines, each audited against its professional standards and university curricula
  (reports in [docs/audit/](docs/audit/)): Psychology (108 chapters), Health, Fitness & Nutrition
  (89), Beauty & Personal Care (62), Business & Management (100) and Marketing & Sales (75).
- Nine new roadmaps: Mental Wellness, Physical Fitness & Wellness, Beauty & Self-Care, Whole-Person
  Wellbeing, Psychologist, Understanding People, Startup Founder, Business Fundamentals (MBA core)
  and Digital Marketer & Growth.
- Now 16 disciplines, 1,866 chapters, 20,634 topics, 3,049 prerequisite links and 22 roadmaps.
  No existing id changed.

## 1.0.0: first public release

- 11 disciplines, 1,432 chapters, 14,439 topics, audited against MSC2020, APS PhySH, CS2023,
  ACS/RSC, ABET/NCEES, the NASA Technology Taxonomy and university curricula
  ([docs/AUDIT.md](docs/AUDIT.md)).
- Every chapter has a level, priority, summary and direct prerequisites (2,430 links, 332 across
  disciplines).
- 13 prerequisite-complete goal roadmaps.
- Dashboard: roadmaps, discipline learning order, path finder, progress, notes and links.
- One JSON file per chapter; `scripts/build.py` validation, `scripts/check_ids.py` id protection,
  and redirects for renamed ids.
- CI validation on pull requests, GitHub Pages deployment, release zips.
