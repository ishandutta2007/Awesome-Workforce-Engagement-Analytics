# Awesome-Workforce-Engagement-Analytics

# Top Workforce Engagement Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employee Listening, Sentiment Analysis & Retention Intelligence*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Engagement Analytics**. These tools help organizations measure employee sentiment, identify engagement drivers, predict attrition risk, and translate survey feedback into actionable retention strategies—moving beyond annual engagement scores to continuous, AI-assisted listening.

**Examples** include Paylocity Modern Workforce Index, Culture Amp, Glint, Peakon, Qualtrics EX, Visier, Lattice Engagement, 15Five, Officevibe, TinyPulse, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting pulse surveys, eNPS tracking, and transparent engagement analytics—ideal for privacy-conscious organizations, HR analysts, and developers building vendor-neutral listening infrastructure without per-employee SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paylocity Modern Workforce Index](https://www.paylocity.com/)**  
  Built-in analytics dashboard within Paylocity's HRIS that benchmarks engagement metrics against industry peers; tracks utilization scores, organizational health, and recognition activity (Impressions) to identify where employee connection is strengthening or lagging .

- **[Culture Amp](https://www.cultureamp.com/)**  
  People science-backed engagement platform with 40+ survey templates, AI comment analysis, and a "Performance Culture Quadrant" mapping engagement against performance confidence; draws on 1.6 billion+ answered questions for benchmarking .

- **[Glint (Microsoft Viva)](https://www.microsoft.com/)**  
  Continuous listening platform now integrated into Microsoft Viva; automates frequent pulse surveys with real-time heat maps, driver impact reports, and manager action planning tools; Synopsys reported a 10-point improvement in "Taking Action" scores and 5-point engagement gains after adopting Glint .

- **[Peakon (Workday)](https://www.workday.com/)**  
  Engagement analytics platform built around 18 core drivers (accomplishment, autonomy, collaboration, growth, recognition, workload, etc.) with API access to driver-level scores and sub-driver breakdowns for granular organizational analysis .

- **[Qualtrics EX](https://www.qualtrics.com/)**  
  Enterprise experience management suite with conversational feedback AI that asks targeted follow-ups based on open-ended responses, retention analytics linking survey data to HRIS records for attrition modeling, and personalized manager action recommendations; early adopters report up to 40% richer insights and 70% more managers creating action plans .

- **[Visier](https://www.visier.com/)**  
  People analytics platform connecting engagement data to business outcomes; claims 293% average ROI and positions itself as 30-50% cheaper than building custom analytics solutions; strong for manufacturing and hourly workforces needing to link engagement with turnover and productivity .

- **[Lattice Engagement](https://lattice.com/)**  
  Performance and engagement platform with AI-powered "Engagement Insights" that summarize open-ended survey comments into 2-7 key trends with actionable recommendations; includes Key Driver Analysis correlating themes with eNPS scores .

- **[15Five](https://www.15five.com/)**  
  Continuous performance management platform with engagement surveys, an HR Outcomes Dashboard, and a Predictive Impact Model that recommends targeted actions based on campaign results; includes Engagement trend tables and breakdowns by group .

- **[Officevibe (Workleap)](https://www.officevibe.com/)**  
  Engagement platform with pulse surveys tracking 10 key drivers, a Turnover report linking HRIS data to engagement trends, and AI-powered "Smart Reports" delivered via email/Slack with recommended next steps .

- **[TinyPulse](https://www.tinypulse.com/)**  
  Engagement survey platform with Key Driver Analysis (KDA) that identifies statistically engaged and disengaged groups using standard deviation calculations, plus a Retention and Turnover Analysis quadrants chart (stuck retention, engaged retention, disengaged turnover, regrettable turnover) with ROI calculator .

## Open-Source GitHub Projects

- **[employee-pulse-survey-enps-engine (ejajmahmud)](https://github.com/ejajmahmud/employee-pulse-survey-enps-engine-fastapi-cve-patch-bot-v2026-b63)**  
  Enterprise-grade pulse survey and eNPS engine built with Python 3.12, LangChain, and FastAPI; collects weekly sentiment feedback, calculates Employee Net Promoter Scores, and identifies burnout trends; includes Docker containerization and CI/CD via GitHub Actions; MIT licensed .

### Additional Strong Open-Source Options

- **LimeSurvey** — Mature open-source survey platform that can be configured for employee pulse surveys and eNPS tracking; self-hosted with extensive question types and reporting.
- **Formbricks** — Open-source survey and experience management tool with in-app survey capabilities; adaptable for internal employee listening when paired with HRIS data.
- **Metabase / Superset** — Open-source BI tools for dashboarding engagement metrics (eNPS trends, driver scores, response rates) on top of survey data stored in a database.
- **Frappe HR** — Open-source HRMS with basic employee feedback and appraisal workflows; serves as an employee data foundation for building custom engagement analytics.

**Frameworks for building custom systems**: Combine **LimeSurvey** or **Formbricks** for survey collection, **employee-pulse-survey-enps-engine** as a reference architecture for automated eNPS and burnout detection, and **Metabase** for dashboards tracking trends over time. Store survey responses in PostgreSQL and join with HRIS data for attrition correlation analysis similar to the Retention quadrants offered by TinyPulse .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Engagement analytics tools handle sensitive employee sentiment data; self-hosted solutions require anonymization controls, response suppression thresholds for small groups (e.g., n<10), and compliance with local privacy regulations.
- Open-source engagement analytics projects are sparse compared to the SaaS market; most self-hosted approaches require combining survey tools with custom analytics pipelines rather than deploying a single turnkey platform.
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- AI-generated insights and recommendations should be treated as decision support, not replacement for human judgment in sensitive people decisions.

---

**Made for HR analysts, people-ops teams, engagement survey administrators, and developers building transparent, self-hostable employee listening systems.**  
Let's make workforce engagement analytics more open, auditable, and employee-centric.
