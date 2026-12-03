# Joshua Haber

**Senior full-stack engineer and technical lead** · Pittsburgh, PA

I've spent 5+ years shipping high-volume, user-facing products in Java/Spring Boot, Angular and React, and I lead a 12-person team at PNC Financial Services. Now I'm focused on fan-facing sports and entertainment products, including [The Haber Process](https://process.jdhaber.com), a live NFL & NBA prop-projection platform I designed, built and run in production.

[Live project](https://process.jdhaber.com) · [Résumé (PDF)](https://process.jdhaber.com/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/joshua-haber/) · [me@jdhaber.com](mailto:me@jdhaber.com)

## Featured projects

### [The Haber Process](https://process.jdhaber.com) · [source](https://github.com/JoshuaDHaber/the-haber-process)
Live NFL and NBA player-prop platform.
- React + TypeScript, FastAPI and PostgreSQL in one Docker container on Railway, refreshed by scheduled jobs. Passwordless sign-in (Google OAuth or email link), mobile-first PWA.
- Walk-forward backtest shows **6–10% lower error** than a last-5-games baseline in every NFL yardage market, with calibration tables published on the site.
- Prices projections against live sportsbook lines; same-game parlays are priced with a Gaussian copula fitted on the backtest.
- GitHub Actions CI runs **500+ backend tests** on SQLite and Postgres plus **240+ front-end tests** on every pull request.

### [MLB Prop Predictor](https://github.com/JoshuaDHaber/MLB-Prop-Predictor)
Daily home run and strikeout projections in Python, from models built from scratch (log5, park factors, weather). A 2025 walk-forward backtest (2,430 games) put strikeout error **9.5% below league average**, with home run odds calibrated within ~1%.

## Experience

**PNC Financial Services** · July 2022 – Present
- **Senior Software Engineer / Technical Lead, Asset Management Group** (January 2026 – Present)
  - Built an AI-assisted Security Vulnerability Analyzer that scans **30 internal applications** against the NIST NVD and Nexus IQ (Sonatype), auto-generating Jira compliance reports and saving **40+ hours** of manual research per iteration.
  - With its automation, cut vulnerabilities from **217 to 1** in a single 6-week release cycle, and now remediate **250+ per month**.
  - Lead a 12-person cross-functional team, raising average sprint throughput **25%**. Build accessible, WCAG-compliant Angular features for a client-facing portal.
- **Software Engineer II → Senior Software Engineer / Technical Lead, Microservices & M365 Integration** (July 2022 – January 2026; promoted April 2025)
  - Built Java/Spring Boot microservices that automate a manual workflow for **250K+ records/yr**, cutting time-to-action **90%**.
  - As sole engineer, replaced manual SharePoint/Excel uploads with a decoupled backend service and OAuth-based M365 integration, eliminating a 2-month reporting lag with zero production incidents.
  - Migrated **45+** legacy Jenkins CI/CD pipelines to containerized, Helm-based deployments.
- **Security Analyst, Anti-Money Laundering Platform** (April 2025 – January 2026, concurrent)
  - Patched high-priority vulnerabilities on an enterprise fraud/AML platform, cutting critical risks **25%** within the first 30 days.

**M&T Bank** · Software Engineer I · June 2021 – July 2022
- Designed the Entity Framework / SQL Server data layer for a consumer sign-up and onboarding app (Angular, .NET Core) that migrated legacy customer data through a major bank merger.
- Automated regression testing with GitLab CI/CD and Postman, cutting test execution time **75%**.

## Skills

| | |
|---|---|
| **Languages** | Java, TypeScript, Python, C#, SQL |
| **Frameworks** | Spring Boot, Angular, React, FastAPI, Node.js, .NET Core, Entity Framework |
| **Databases** | PostgreSQL, SQL Server, MongoDB |
| **Cloud & DevOps** | Docker, Helm, OpenShift, Railway, GitHub Actions, GitLab CI/CD, Jenkins, uDeploy |
| **AI & Tooling** | Claude Code, GitHub Copilot, Nexus IQ (Sonatype), Postman |

## Education

**Rochester Institute of Technology** · B.S. Web and Mobile Computing (New Media Interactive Development) · May 2021  
Summa Cum Laude · Outstanding Undergraduate Scholar · Dean's List · Certified SAFe® Scrum Master

Lifelong sports fan: I attend 50+ NHL, NBA, MLB and NFL games every year.
