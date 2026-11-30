<div align="center">

# Mohammed Khalandar

### Junior Java Backend Developer

**Secure APIs · Enterprise Applications · Database Engineering · Automated Testing**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammad-khalandar-3550122a6/)
![Open to work](https://img.shields.io/badge/Open_to_Work-Junior_Developer-16803C?style=for-the-badge)

</div>

2025 graduate focused on Java backend and full-stack development. I build applications with secure REST APIs, relational data models, maintainable architecture and reproducible testing.

**Seeking:** Junior Java Developer, Backend Developer, Software Engineer and Full-Stack Developer roles.

## Engineering achievements

| Achievement | Evidence |
| --- | --- |
| Secure multi-tenant Java application | [SUPPLYGUARD: 5/5 hosted CI jobs passed](https://github.com/Mohammedkhalandar/supplyguard-portfolio/actions/runs/46200045011) |
| Authenticated application demonstration | [8 genuine local QA screenshots](https://github.com/Mohammedkhalandar/supplyguard-portfolio#application-screenshots) |
| Automated full-stack quality verification | [Shaikh's Food Delivery: 300 tests, 157 browser assertions and 34 clean axe scans in historical local QA](https://github.com/Mohammedkhalandar/shaikhs-food-delivery/blob/main/TEST_REPORT.md) |
| Automated .NET Release build and dependency audit | [CommerceOS: successful main-branch CI](https://github.com/Mohammedkhalandar/CommerceOS/actions/runs/46201158935) |
| Dependency vulnerability remediation | [OpsPilotNext: patched cryptography dependency and verified CI before merge](https://github.com/Mohammedkhalandar/OpsPilotNext/pull/1) · [Passing repair build](https://github.com/Mohammedkhalandar/OpsPilotNext/actions/runs/46201183089) |
| Backend and end-to-end regression verification | [IncidentIQ: passing backend and E2E jobs](https://github.com/Mohammedkhalandar/IncidentIQ/actions/runs/46200358971) |

These results are scoped to their linked revisions and environments. The linked npm dependency audit runs for [IncidentIQ](https://github.com/Mohammedkhalandar/IncidentIQ/actions/runs/46200358971) and [Shaikh's Food Delivery](https://github.com/Mohammedkhalandar/shaikhs-food-delivery/actions/runs/46200003747) reported failures. The results apply to the revisions and checks shown in those runs.

## Flagship project — SUPPLYGUARD

### [Enterprise Supplier Compliance & Risk Management Platform](https://github.com/Mohammedkhalandar/supplyguard-portfolio)

[![CI](https://github.com/Mohammedkhalandar/supplyguard-portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mohammedkhalandar/supplyguard-portfolio/actions)

**Java 21 · Spring Boot · React · TypeScript · PostgreSQL · Keycloak · Docker**

A multi-tenant enterprise application for supplier onboarding, compliance evidence, staged approvals and explainable procurement risk.

- Server-side tenant isolation, OAuth2/OIDC with PKCE, role-based authorization and audit history.
- Private versioned documents, checksum validation and ClamAV scanning integration.
- Sequential approval workflows, deterministic procurement eligibility and explainable risk assessment.
- Flyway migrations, automated integration tests, frontend validation and dependency security checks.

| Engineering evidence | Result |
| --- | --- |
| [Hosted CI, commit e29649e](https://github.com/Mohammedkhalandar/supplyguard-portfolio/actions/runs/46200045011) | All 5 jobs passed |
| [Application screenshots](https://github.com/Mohammedkhalandar/supplyguard-portfolio#application-screenshots) | 8 authenticated local QA captures |
| [Architecture](https://github.com/Mohammedkhalandar/supplyguard-portfolio/blob/main/docs/ARCHITECTURE.md) | Spring Boot modular monolith |
| [Demo walkthrough](https://github.com/Mohammedkhalandar/supplyguard-portfolio/blob/main/docs/DEMO-WALKTHROUGH.md) | Reproducible local workflows |

<div align="center">
<a href="https://github.com/Mohammedkhalandar/supplyguard-portfolio#application-screenshots">
<img src="https://raw.githubusercontent.com/Mohammedkhalandar/supplyguard-portfolio/main/docs/screenshots/command-center-dark.png" width="94%" alt="SUPPLYGUARD authenticated Command Center, dark theme, synthetic data" />
</a>
<br/>
<sub>Actual local QA application screenshot using synthetic data. Not a production deployment.</sub>
</div>

[Source code](https://github.com/Mohammedkhalandar/supplyguard-portfolio) · [Engineering review](https://github.com/Mohammedkhalandar/supplyguard-portfolio/blob/main/docs/PORTFOLIO.md) · [All screenshots](https://github.com/Mohammedkhalandar/supplyguard-portfolio#application-screenshots)

## Engineering case studies

- **ResilienceGuard — dependency failures and retry trade-offs:** Java 21, Spring Boot, and PostgreSQL. The public study records 864 paired comparisons across 24 configurations. In a recorded three-service fixture, retry-once reduced modeled impact from 7 to 4 node-trials with 6 additional attempts. [Technical case study](https://github.com/Mohammedkhalandar/resilienceguard-portfolio/blob/main/CASE_STUDY.md) · [Interactive demo](https://mohammedkhalandar.github.io/resilienceguard-portfolio/)
- **SUPPLYGUARD — authorization and document safety:** [Testing evidence](https://github.com/Mohammedkhalandar/supplyguard-portfolio/blob/main/docs/TESTING.md) describes tenant and role denial, checksum verification, ClamAV integration and bounded synthetic load (600/600 successful read-only requests in historical local QA). This is not a production capacity benchmark.
- **Shaikh's Food Delivery — checkout reliability and frontend performance:** [November 17 verification report](https://github.com/Mohammedkhalandar/shaikhs-food-delivery/blob/main/TEST_REPORT.md) documents retry-safe checkout, PostgreSQL integration, layout fixes and controlled browser experiments. Historical local results: 300 tests passed, 157 browser assertions and 34 clean axe scans; median lab LCP 1.501 s mobile / 0.530 s desktop. Field acceptance remains open.

## Public repository index

**Java backend & reliability**

| Repository | Focus |
| --- | --- |
| [SUPPLYGUARD](https://github.com/Mohammedkhalandar/supplyguard-portfolio) | Supplier compliance, versioned evidence and staged approvals. |
| [ResilienceGuard](https://github.com/Mohammedkhalandar/resilienceguard-portfolio) | Public case study, recorded benchmarks and an interactive demo. |
| [IncidentIQ](https://github.com/Mohammedkhalandar/IncidentIQ) | Report, assign and resolve incidents through a shared queue. |

**Full-stack workflows**

| Repository | Focus |
| --- | --- |
| [Shaikh’s Food Delivery](https://github.com/Mohammedkhalandar/shaikhs-food-delivery) | Server-priced checkout, restaurant operations and cash-on-delivery. |
| [Shaikh’s Food Delivery demo](https://github.com/Mohammedkhalandar/shaikhs-food-delivery-demo) | Companion storefront with a fictional ordering experience. |
| [ShopSphere](https://github.com/Mohammedkhalandar/Ecommerece) | Group capstone for an e-commerce workflow. |

**APIs & data**

| Repository | Focus |
| --- | --- |
| [CommerceOS](https://github.com/Mohammedkhalandar/CommerceOS) | Modular commerce backend with inventory reservations and order APIs. |
| [OpsPilotNext](https://github.com/Mohammedkhalandar/OpsPilotNext) | Company and employee APIs with layered architecture and JWT sessions. |
| [Student Management API](https://github.com/Mohammedkhalandar/StudentManagementAPI) | Student record APIs with versioning, authentication and health checks. |

**Practice**

| Repository | Focus |
| --- | --- |
| [LeetCode Solutions](https://github.com/Mohammedkhalandar/LeetCode-Solutions) | Algorithm practice and solution notes. |

**Other repositories**

| Repository | Focus |
| --- | --- |
| [FoodDelivery-master](https://github.com/Mohammedkhalandar/FoodDelivery-master) | Reference sample for an ASP.NET food delivery application. |
| [web-bugs](https://github.com/Mohammedkhalandar/web-bugs) | Web Compatibility community issue tracker repository. |
| [sample](https://github.com/Mohammedkhalandar/sample) | Empty repository. |
| [GitHub profile README](https://github.com/Mohammedkhalandar/MohammedKhalandar) | GitHub profile and public project directory. |

## Technical skills

<div align="center">
<img src="https://skillicons.dev/icons?i=java,spring,cs,dotnet,ts,react,nextjs,postgres,mysql,redis,docker,git,githubactions&perline=7" alt="Java, Spring, C sharp, .NET, TypeScript, React, Next.js, PostgreSQL, MySQL, Redis, Docker, Git and GitHub Actions" />
</div>

| Area | Skills |
| --- | --- |
| Languages | Java, C#, TypeScript, JavaScript, SQL, Python |
| Backend | Spring Boot, Spring Security, ASP.NET Core, REST APIs, OpenAPI |
| Frontend | React, Next.js, TypeScript, HTML, CSS |
| Data | PostgreSQL, MySQL, SQL Server, Redis, EF Core, Prisma, Flyway |
| Security | OAuth2, OIDC, JWT, Keycloak, RBAC, tenant isolation |
| Architecture | Modular monolith, layered architecture, SOLID, dependency injection |
| Quality & tooling | Integration testing, Vitest, Playwright, Maven, Docker Compose, GitHub Actions, Postman |

## Connect

I welcome entry-level software engineering opportunities and technical discussions about Java, backend systems and full-stack applications.

[LinkedIn](https://www.linkedin.com/in/mohammad-khalandar-3550122a6/) · [GitHub repositories](https://github.com/Mohammedkhalandar?tab=repositories)

---

<div align="center">
<strong>Design clearly. Build securely. Verify with evidence.</strong>
</div>
