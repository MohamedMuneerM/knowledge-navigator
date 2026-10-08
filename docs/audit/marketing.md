# Audit: Marketing & Sales (`mk`)

## 1. Verdict

**Before:** the discipline did not exist (0 chapters, 0 topics).
**Now:** 75 chapters and 1,010 topics (943 top-level topics plus 67 sub-topics) in 9 categories. The discipline starts at Principles of Marketing and Marketing Maths & Metrics, which need only school arithmetic, and goes up to graduate-level chapters on choice models, marketing mix modelling and consumer neuroscience. It covers every domain of the AMA PCM Marketing Management outline, the modules of the CIM Level 4 and Level 6 qualifications, the parts of Kotler & Keller's *Marketing Management*, the Wharton and Kellogg marketing elective lists, the DMI digital diploma modules, and the knowledge areas of the UK B2B Sales Professional standard. The validator (`python scripts/build.py --discipline marketing`) reports 0 errors and 0 warnings.

## 2. Sources checked

Professional bodies and certifications
- Chartered Institute of Marketing (CIM) qualifications overview (Level 4 Certificate, Level 6 Diploma, Level 7 Postgraduate Diploma): https://www.cim.co.uk/qualifications/
- CIM Level 4 Certificate in Professional Digital Marketing: https://www.cim.co.uk/qualifications/certificate-in-professional-digital-marketing/
- CIM Level 4 Certificate in Professional Marketing module list (Marketing Impact, Planning Integrated Campaigns, Content Marketing, Responsible Marketing, SEO, MarTech, Social Media Marketing), from a teaching centre: https://www.loucoll.ac.uk/courses/level-4-chartered-institute-of-marketing-cim-certificate-in-professional-marketing
- CIM Level 6 Diploma structure (mandatory Strategy & Planning and Brand Proposition; electives Societal Impact, Commercial Intelligence, AI Marketing, SEO & Paid Search Management), as published on the CIM qualifications pages above
- American Marketing Association, PCM Marketing Management certification (domains: strategy; global, ethical and sustainable marketing; information and insight; buyers and markets; the offering; pricing; delivering value; communicating value): https://www.ama.org/certifications/marketing-management-certification/ and overview https://ama.org/pcm
- AMA PCM Digital Marketing certification (social, paid search, email, SEO and analytics, content): https://ama.org/digital-marketing-certification
- Digital Marketing Institute, Professional Diploma in Digital Marketing (modules: introduction, content, social, SEO, paid search, display and video, email, website optimisation, analytics, strategy): https://digitalmarketinginstitute.com/ and module list at https://dumgal.ac.uk/course/dmi-professional-diploma-in-digital-marketing
- Association of Professional Sales: https://www.associationofprofessionalsales.com/
- Institute for Apprenticeships, B2B Sales Professional standard (knowledge areas: prospecting and qualification, sales planning, solution development, proposals, commercial acumen, post-sales delivery, consultative selling, negotiation and closing, psychology of sales, digital business): https://www.instituteforapprenticeships.org/media/6831/case-study-b2b-sales-professional-ksbs-and-he-outcomes.pdf

Textbooks
- Kotler, Armstrong & Balasubramanian, *Principles of Marketing*, 19th ed.: https://www.pearson.com/en-us/subject-catalog/p/principles-of-marketing/P200000009859/9780137927173
- Kotler, Keller & Chernev, *Marketing Management*, 16th ed.: https://www.pearson.com/en-gb/subject-catalog/p/marketing-management-global-edition/P200000004662
- Keller & Swaminathan, *Strategic Brand Management*, 5th ed.: https://www.pearson.com/store/p/strategic-brand-management-building-measuring-and-managing-brand-equity/P200000005947
- Solomon, *Consumer Behavior: Buying, Having, and Being*, 13th ed.: https://www.pearson.com/store/p/consumer-behavior-rental-edition-/P100002530305
- Sales methods compared in the consultative selling chapter: Rackham, *SPIN Selling* (1988); Dixon & Adamson, *The Challenger Sale* (2011); the MEDDIC/MEDDPICC qualification framework

University programmes
- Wharton undergraduate marketing course list: https://marketing.wharton.upenn.edu/ug-course-list/
- Wharton MBA marketing course list: https://marketing.wharton.upenn.edu/mba-program-course-list
- Kellogg MBA marketing major: https://kellogg.northwestern.edu/programs/full-time-mba/academics/majors-pathways/marketing-major
- University of Leeds, BSc Marketing: https://courses.leeds.ac.uk/k047/
- Lancaster University, BSc Marketing: https://lancaster.ac.uk/study/undergraduate/courses/marketing-bsc-hons-n500
- University of Strathclyde, BA Marketing: https://www.strath.ac.uk/courses/undergraduate/marketing/

Marketing science and evidence
- Ehrenberg-Bass Institute for Marketing Science (How Brands Grow, mental and physical availability, distinctive assets): https://marketingscience.info/
- IPA, Binet & Field, *The Long and the Short of It* and follow-up work: https://ipa.co.uk/knowledge/ipa-blog/the-next-chapter-for-the-long-and-the-short-of-it/
- Marketing Science Institute research priorities 2024-2026 (analytics and AI, customer experience, stakeholders, innovation): https://www.msi.org/research/
- Gartner B2B buying research (six buying jobs, little time with suppliers): https://www.gartner.com/en/newsroom/press-releases/2018-10-09-gartner-says-the-marketing-to-sales-handoff-should-no-longer-exist

Digital practice and law
- Google Search Central, SEO Starter Guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- Google Skillshop (Google Ads, Google Analytics 4): https://skillshop.withgoogle.com/
- Google email sender guidelines (authentication, bulk-sender rules): https://support.google.com/a/answer/81126
- HubSpot Academy (inbound, content, email, CRM): https://academy.hubspot.com/
- Meta Blueprint / Meta business learning: https://www.facebook.com/business/learn
- UK ICO, direct marketing and PECR guidance: https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/
- GDPR text: https://gdpr-info.eu/
- US FTC, CAN-SPAM compliance guide: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- US FTC, endorsements, influencers and reviews: https://www.ftc.gov/business-guidance/advertising-marketing/endorsements-influencers-reviews
- UK Advertising Standards Authority, advertising codes: https://www.asa.org.uk/codes-and-rulings/advertising-codes.html

## 3. Coverage checklist

### AMA PCM Marketing Management domains

| Domain | Chapters | Status |
|---|---|---|
| Marketing strategy | mk-marketing-strategy-planning, mk-segmentation-targeting-positioning, mk-go-to-market-startups | ➕ added |
| Global, ethical and sustainable marketing | mk-international-marketing, mk-marketing-ethics-sustainability, mk-marketing-law-regulation | ➕ added |
| Managing information for marketing insights | mk-customer-research-basics, mk-marketing-research-analytics, mk-qualitative-consumer-research, mk-customer-analytics | ➕ added |
| Buyers and markets | mk-consumer-behavior, mk-persuasion-behavioral-economics, mk-b2b-marketing (organisational buying) | ➕ added |
| The offering: product and service | mk-product-management, mk-new-product-development, mk-services-marketing, mk-brand-management | ➕ added |
| Pricing decisions | mk-pricing-fundamentals, mk-pricing-strategy-analytics | ➕ added |
| Delivering the value offering | mk-distribution-channels, mk-retail-shopper-marketing, mk-ecommerce-marketing | ➕ added |
| Communicating the value offering | mk-integrated-marketing-communications, mk-advertising-creative-strategy, mk-media-planning-buying, mk-public-relations | ➕ added |

### CIM qualifications (Level 4 and Level 6 modules)

| Module | Chapters | Status |
|---|---|---|
| Marketing Impact (role of marketing, environment, behaviour, research, mix) | mk-marketing-principles, mk-consumer-behavior, mk-customer-research-basics | ➕ added |
| Planning Integrated Campaigns | mk-integrated-marketing-communications, mk-media-planning-buying | ➕ added |
| Customer Experience | mk-customer-experience-management, mk-services-marketing | ➕ added |
| Content Marketing | mk-content-marketing, mk-copywriting-storytelling | ➕ added |
| Social Media Marketing | mk-social-media-marketing, mk-paid-social-advertising | ➕ added |
| Responsible Marketing / Societal Impact | mk-marketing-ethics-sustainability, mk-nonprofit-social-marketing | ➕ added |
| SEO; SEO & Paid Search Management | mk-search-engine-optimization, mk-paid-search | ➕ added |
| MarTech | mk-martech-data-stack, mk-crm-marketing-automation | ➕ added |
| Strategy & Planning | mk-marketing-strategy-planning | ➕ added |
| Brand Proposition | mk-brand-management, mk-segmentation-targeting-positioning | ➕ added |
| Commercial Intelligence | mk-marketing-research-analytics, mk-customer-analytics, mk-marketing-roi-budgeting | ➕ added |
| AI Marketing | mk-ai-in-marketing | ➕ added |

### Kotler & Keller *Marketing Management* and Kotler & Armstrong *Principles of Marketing*

| Part | Chapters | Status |
|---|---|---|
| Defining marketing; planning and management | mk-marketing-principles, mk-marketing-strategy-planning, mk-marketing-leadership-organization | ➕ added |
| Understanding the market (environment, consumer and business markets, research) | mk-marketing-principles, mk-consumer-behavior, mk-b2b-marketing, mk-marketing-research-analytics | ➕ added |
| Developing strategy (segmentation, value proposition and positioning) | mk-segmentation-targeting-positioning, mk-product-marketing | ➕ added |
| Designing value (products, services, brands) | mk-product-management, mk-services-marketing, mk-brand-management | ➕ added |
| Pricing and sales promotion | mk-pricing-fundamentals, mk-pricing-strategy-analytics, mk-sales-promotion-direct-marketing | ➕ added |
| Communicating value (IMC, digital campaigns, personal selling, direct marketing) | mk-integrated-marketing-communications, mk-digital-marketing, mk-sales-fundamentals, mk-sales-promotion-direct-marketing | ➕ added |
| Delivering value (channels, retailing) | mk-distribution-channels, mk-retail-shopper-marketing | ➕ added |
| Growth (competitive dynamics, new offerings, loyalty, global markets) | mk-marketing-strategy-planning, mk-new-product-development, mk-retention-loyalty, mk-international-marketing | ➕ added |
| Socially responsible marketing | mk-marketing-ethics-sustainability | ➕ added |
| Marketing metrics (Kotler appendices; Farris-style metrics) | mk-marketing-maths-metrics, mk-marketing-roi-budgeting | ➕ added |

### Keller *Strategic Brand Management* and Solomon *Consumer Behavior*

| Area | Chapters | Status |
|---|---|---|
| Brand equity, positioning, resonance and value chain | mk-brand-management | ➕ added |
| Brand elements, marketing programmes, IMC for brands, digital branding | mk-brand-management, mk-integrated-marketing-communications, mk-design-for-marketers | ➕ added |
| Measuring brand equity, brand architecture, extensions, managing over time, global brands | mk-brand-management, mk-international-marketing | ➕ added |
| Consumer well-being, perception, learning and memory, motivation, self, personality, attitudes | mk-consumer-behavior | ➕ added |
| Decision making and choice heuristics | mk-consumer-behavior, mk-persuasion-behavioral-economics | ➕ added |
| Groups, social media, income and class, subcultures, culture | mk-consumer-behavior, mk-social-media-marketing | ➕ added |

### University catalogues (Wharton, Kellogg, Leeds, Lancaster, Strathclyde)

| Course | Chapters | Status |
|---|---|---|
| Introduction to Marketing / Marketing Strategy / Models for Marketing Strategy | mk-marketing-principles, mk-marketing-strategy-planning, mk-marketing-models-choice-analytics | ➕ added |
| Consumer Behavior; Advances in Consumer Behaviour | mk-consumer-behavior, mk-persuasion-behavioral-economics, mk-qualitative-consumer-research | ➕ added |
| Data and Analysis for Marketing Decisions; Marketing Analytics; Customer Analytics and AI | mk-marketing-research-analytics, mk-customer-analytics, mk-ai-in-marketing | ➕ added |
| Applied Probability Models in Marketing; Managing Customer Value | mk-marketing-models-choice-analytics, mk-customer-analytics | ➕ added |
| Strategic Brand Management; FMCG Brand Building | mk-brand-management, mk-brand-growth-marketing-science | ➕ added |
| Pricing Strategies; Retail Analytics and Pricing | mk-pricing-fundamentals, mk-pricing-strategy-analytics, mk-retail-shopper-marketing | ➕ added |
| Principles of Advertising; Advertising Strategy | mk-advertising-creative-strategy, mk-media-planning-buying | ➕ added |
| Digital Marketing, Social Media and E-Commerce | mk-digital-marketing, mk-social-media-marketing, mk-ecommerce-marketing | ➕ added |
| New Product Management; Launching New Products; Idea Generation | mk-new-product-development, mk-product-marketing | ➕ added |
| Entrepreneurial Marketing | mk-go-to-market-startups | ➕ added |
| Principles of Retailing; Omnichannel Experience | mk-retail-shopper-marketing, mk-customer-experience-management | ➕ added |
| Marketing for Social Impact; Social Marketing | mk-nonprofit-social-marketing | ➕ added |
| Consumer Neuroscience; Brain Science for Business | mk-neuromarketing-evidence | ➕ added |
| Contagious (word of mouth) | mk-consumer-behavior, mk-social-media-marketing, mk-growth-marketing | ⚠️ topics, not a chapter |
| Law of Marketing and Antitrust | mk-marketing-law-regulation | ➕ added |
| Marketing Luxury | mk-luxury-fashion-beauty-marketing | ➕ added |
| Managing Customer Relationships | mk-retention-loyalty, mk-crm-marketing-automation | ➕ added |
| International Marketing; Global Consumer Behaviour | mk-international-marketing | ➕ added |
| Sports Marketing | none | ⛔ excluded (see section 7) |

### Marketing science evidence

| Area | Chapters | Status |
|---|---|---|
| Ehrenberg-Bass laws: double jeopardy, duplication of purchase, NBD-Dirichlet, mental and physical availability, distinctive assets | mk-brand-growth-marketing-science, mk-marketing-models-choice-analytics, mk-brand-management | ➕ added |
| Binet & Field: brand versus activation, share of voice, emotional effects | mk-brand-growth-marketing-science, mk-marketing-strategy-planning, mk-marketing-roi-budgeting | ➕ added |
| MSI priorities: analytics, AI and measurement | mk-attribution-mix-modeling, mk-ai-in-marketing, mk-customer-analytics | ➕ added |
| MSI priorities: customer experience and the fragmented journey | mk-customer-experience-management, mk-web-product-analytics | ➕ added |
| MSI priorities: privacy changes | mk-privacy-consent-data-protection, mk-programmatic-display, mk-mobile-app-marketing | ➕ added |
| Replication and evidence checks on persuasion and neuromarketing | mk-persuasion-behavioral-economics, mk-neuromarketing-evidence | ➕ added |

### Digital practice (DMI, AMA digital, Google, HubSpot, Meta) and law

| Area | Chapters | Status |
|---|---|---|
| Digital fundamentals and strategy | mk-digital-marketing, mk-marketing-strategy-planning | ➕ added |
| Website optimisation and CRO | mk-conversion-rate-optimization | ➕ added |
| SEO (Google Search Central) | mk-search-engine-optimization | ➕ added |
| Paid search (Google Ads) | mk-paid-search | ➕ added |
| Paid social (Meta Blueprint and other platforms) | mk-paid-social-advertising | ➕ added |
| Display, video, programmatic and connected TV | mk-programmatic-display, mk-video-creator-platforms | ➕ added |
| Social media, content and inbound (HubSpot) | mk-social-media-marketing, mk-content-marketing | ➕ added |
| Email, deliverability and lifecycle | mk-email-lifecycle-marketing | ➕ added |
| Marketing automation and CRM | mk-crm-marketing-automation, mk-martech-data-stack | ➕ added |
| Affiliate, influencer and partnerships | mk-influencer-affiliate-partnerships | ➕ added |
| Mobile and app marketing | mk-mobile-app-marketing | ➕ added |
| E-commerce and marketplaces (including Amazon and retail media) | mk-ecommerce-marketing, mk-marketplace-retail-media | ➕ added |
| Analytics (GA4) and experimentation | mk-web-product-analytics, mk-ab-testing-experimentation | ➕ added |
| Attribution and marketing mix modelling | mk-attribution-mix-modeling | ➕ added |
| GDPR, ePrivacy/PECR, CAN-SPAM, consent | mk-privacy-consent-data-protection, mk-email-lifecycle-marketing | ➕ added |
| Advertising codes, endorsements and reviews | mk-marketing-law-regulation, mk-influencer-affiliate-partnerships | ➕ added |

### Sales (APS, B2B Sales Professional standard, Gartner)

| Area | Chapters | Status |
|---|---|---|
| Prospecting and qualification | mk-prospecting-lead-generation | ➕ added |
| Sales planning, consultative selling, pitching | mk-sales-fundamentals, mk-consultative-selling-methods | ➕ added |
| SPIN, Challenger, Solution Selling, MEDDIC, Sandler compared | mk-consultative-selling-methods | ➕ added |
| Solution development and proposals; complex deals; tenders | mk-enterprise-b2b-sales | ➕ added |
| Negotiation and closing | mk-sales-negotiation | ➕ added |
| Commercial acumen | mk-marketing-maths-metrics, mk-pricing-strategy-analytics | ➕ added |
| Post-sales delivery, account management, customer success | mk-account-management-customer-success, mk-retention-loyalty | ➕ added |
| Psychology of sales and ethical selling | mk-sales-fundamentals, mk-persuasion-behavioral-economics, mk-marketing-ethics-sustainability | ➕ added |
| Leveraging digital business; RevOps | mk-revenue-operations, mk-crm-marketing-automation | ➕ added |
| Sales management (territories, quotas, compensation) | mk-sales-management | ➕ added |
| Gartner buying jobs and buyer enablement | mk-b2b-marketing, mk-enterprise-b2b-sales | ➕ added |

## 4. Grouping

There were no existing chapters, so nothing was moved. The 9 categories run from foundational to applied: Marketing Foundations → Customers & Insight → Brand & Strategy → Product, Price & Place → Communications & Creative → Digital Marketing → Growth & Analytics → Sales & Customer Relationships → Specialised Marketing. The sales category is named "Sales & Customer Relationships" because retention, loyalty and customer success sit there too.

Design decisions:
- Two research on-ramps. Customer Discovery & Market Research Basics (level 2) is the founder-friendly version and needs only descriptive statistics. Marketing Research & Analytics (level 3) is the full degree course and builds on `bu-business-statistics-analytics`.
- Ehrenberg-Bass and IPA effectiveness research has its own chapter (How Brands Grow: Evidence-Based Marketing) rather than being spread thinly. Several of its findings contradict common practice on loyalty and targeting, and learners need to see them together.
- Persuasion and behavioural economics are one chapter that ends on dark patterns and their regulation, so influence techniques are always taught alongside their ethical limits.
- Smaller subjects are topics, not chapters: organisational buying (in B2B Marketing), survey design (in Marketing Research & Analytics), technical SEO (a sub-topic group in SEO), storytelling (in Copywriting & Storytelling), affiliate marketing (in Influencer, Affiliate & Partnership Marketing), conjoint analysis (in Marketing Models & Choice Analytics and New Product Development), product analytics (in Web & Product Analytics), and word of mouth (in Consumer Behaviour and Social Media Marketing).
- General business subjects belong to `bu`: corporate finance, accounting, strategy, organisational behaviour, entrepreneurship and microeconomics are linked by prerequisite or `related`, not duplicated.

## 5. What was added

All 75 chapters are new. By priority: 14 core, 43 important, 14 advanced and 4 optional. By level: 3 at level 1, 32 at level 2, 36 at level 3 and 4 at level 4. There are no level-5 chapters, because the scope is degree, MBA and professional practice rather than doctoral research.

Core chapters: Principles of Marketing, Marketing Maths & Metrics, Consumer Behaviour, Customer Discovery & Market Research Basics, Marketing Research & Analytics, Segmentation Targeting & Positioning, Marketing Strategy & Planning, Brand Management, Product & Portfolio Management, Pricing Fundamentals, Integrated Marketing Communications, Digital Marketing Fundamentals, Web & Product Analytics, Selling & Sales Fundamentals.

Cross-discipline links:
- Prerequisites: `ma-arithmetic-pre-algebra`, `ma-descriptive-statistics` (level 1-2 chapters); `bu-business-statistics-analytics`, `bu-financial-accounting`, `bu-microeconomics-for-business` (level 3); `bu-regression-forecasting` (Attribution, Incrementality & Marketing Mix Modelling) and `ma-regression-analysis` (Marketing Models & Choice Analytics) at level 4.
- Related: 28 marketing chapters link to 29 business chapters, 23 of the pairs in both directions (for example mk-product-management ↔ bu-product-management, mk-sales-negotiation ↔ bu-negotiation, mk-marketing-law-regulation ↔ bu-business-law, mk-international-marketing ↔ bu-international-business). 7 chapters link to psychology, including mk-consumer-behavior ↔ py-consumer-psychology, mk-persuasion-behavioral-economics ↔ py-social-influence-persuasion, mk-neuromarketing-evidence ↔ py-affective-social-neuroscience and mk-qualitative-consumer-research ↔ py-qualitative-research-methods. mk-health-wellness-marketing links to `hf-introduction-to-health-wellness` and `hf-health-promotion-communication`; mk-luxury-fashion-beauty-marketing links to `be-introduction-to-beauty-science` and `be-beauty-industry-careers`; mk-marketing-law-regulation links to `be-product-testing-claims`. Other `related` links go to maths chapters (statistics, econometrics, game theory), `ai-business-analytics`, `ai-exploratory-data-analysis-eda`, `ai-causal-inference`, `ai-recommender-systems`, `ai-data-mining`, `ai-llm-application-engineering`, `ai-fairness-in-ml`, `ai-privacy-in-ai`, `ai-ml-experimentation-evaluation`, `ai-data-engineering`, `cs-ux-design`, `cs-hci`, `cs-web-fundamentals`, `cs-databases`, `cs-information-visualization`, `cs-security-governance-privacy`, `cs-computing-ethics`, `cs-mobile-development`, `bi-cognitive-neuroscience` and `bi-pharmacology`.

## 6. Learning-order notes

The only chapter with no prerequisites is Principles of Marketing. The main spine is Principles of Marketing → Consumer Behaviour → Segmentation, Targeting & Positioning → Integrated Marketing Communications / Brand Management / Marketing Strategy & Planning.

Branches off the spine:
- Insight: Customer Discovery & Market Research Basics → Marketing Research & Analytics → Qualitative Research, Customer Analytics, Marketing Models & Choice Analytics.
- Digital: Digital Marketing Fundamentals → SEO, Paid Search, Paid Social, Social, Email → CRM & Automation → Martech & Data Stack.
- Measurement: Web & Product Analytics → A/B Testing → Growth Marketing and Attribution & Marketing Mix Modelling (which also needs `bu-regression-forecasting`).
- Sales: Selling & Sales Fundamentals → Prospecting, Consultative Methods, Negotiation, Sales Management → Enterprise Sales and Revenue Operations.

Accessibility. Every level 1-2 chapter can be reached with only `mk` level 1-2 chapters, `ma-arithmetic-pre-algebra` and `ma-descriptive-statistics`. No level 1-2 chapter depends on a `bu` chapter or on any chapter that leads into calculus. Calculus-based maths enters only through `ma-regression-analysis`, which only Marketing Models & Choice Analytics (level 4) requires. Attribution & Marketing Mix Modelling builds on `bu-regression-forecasting`, which needs no calculus, and links `ma-regression-analysis` through `related`.

The longest chain within the discipline has 6 chapters (for example Principles → Consumer Behaviour → STP → IMC → Media Planning & Buying → Programmatic, Display & Connected TV). The validator lays the discipline out in 7 stages.

## 7. Open questions and deliberate exclusions

- Sports, entertainment, tourism and hospitality marketing are excluded as separate chapters. They are applications of services, brand and sponsorship content, which are covered by Services Marketing, Brand Management and Events, Experiential Marketing & Sponsorship. Any of them could become an optional chapter later.
- Word of mouth and virality (Wharton's "Contagious") are topics spread across three chapters rather than a chapter of their own.
- Supply chain, logistics and operations are owned by `bu`. Distribution & Channel Management covers only the marketing side.
- Privacy law is described at the level of a professional syllabus and is not legal advice. Rules change often (for example US state privacy laws and platform consent requirements), so these topics will need periodic review.
- Platform names (Google, Meta, TikTok, Amazon, GA4) appear only as examples. Topics are worded around durable principles so they don't date when platforms change.
- Several chapters overlap with business chapters: Sales Negotiation & Closing with `bu-negotiation`, Marketing Law & Regulation with `bu-business-law`, International & Global Marketing with `bu-international-business`, and Product & Portfolio Management with `bu-product-management`, among others. Each pair is linked both ways through `related`. The marketing chapters take the customer angle and the business ones the management angle, so both are kept.
