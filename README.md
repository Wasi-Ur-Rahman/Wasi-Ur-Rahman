# Hi, I'm Wasi Ur Rahman

Backend-focused software engineer at **WellDev** in Dhaka, Bangladesh. I build and maintain **RMS**, a multi-tenant recruitment SaaS used across 5+ countries, working mostly in Ruby on Rails, PostgreSQL and Sidekiq. Before industry, I spent years on competitive programming (ICPC Asia Dhaka Regionalist, Codeforces Expert).

[Portfolio](https://wasi-ur-rahman.com) · [LinkedIn](https://www.linkedin.com/in/wasi-ur-rahman-2686a5183/) · [Email](mailto:wasiurrahaman247@gmail.com) · [Codeforces](https://codeforces.com/profile/Wasi_Ur)

## What I work on

- **Performance:** cut a high-traffic activity-tracking API from ~3s to under 500ms by removing N+1 queries and reworking the grouping logic.
- **Infrastructure and upgrades:** led the multi-tenancy migration from `activerecord-multi-tenant` to `acts_as_tenant` on Rails 8, and restored background job processing after a production Sidekiq outage.
- **Security:** CVE triage and penetration-test remediation for a production SaaS.
- **Open source:** [`queue_migration_audit`](https://github.com/Wasi-Ur-Rahman), a Ruby gem that audits a codebase before migrating from Sidekiq to Solid Queue, and a [System Design tutorial in Bengali](https://github.com/Wasi-Ur-Rahman/System-Design-Tutorial).

## Experience

**Junior Software Engineer, WellDev** (Feb 2026 – present, Dhaka, hybrid)
- Fixed a production Sidekiq outage, restoring background job processing across the platform.
- Led the migration from `activerecord-multi-tenant` to `acts_as_tenant` using production-safe constraint validation.
- Cut response time on the recruiters' activity-tracking endpoint about 6× (3s to under 500ms).
- Shipped location-based eligibility checks for job applications, using IP geolocation and indexed Postgres arrays.
- Built and open-sourced `queue_migration_audit`, a Ruby gem with a CLI, four scanners and a full test suite.
- Assessed CVEs (PostgreSQL JDBC, postgresql_anonymizer) for exploitability in RMS and documented the remediation.
- Refactored Grape entities to share business logic across job types, and delivered a Reverse Interview Stage feature with concurrency-safe state transitions.

**Trainee Software Engineer, WellDev** (Aug 2025 – Feb 2026, Dhaka)
- Built a Job Portal with role-based access, AI resume parsing and Elasticsearch-powered job recommendations.
- Designed recruiter and candidate workflows with notifications and analytics dashboards on Grape APIs, with Sidekiq and Redis for background work.

**Junior Software Engineer, weDevs** (Apr 2025 – Jul 2025)
- Fixed critical Admin Coupon bugs in a high-traffic WooCommerce SaaS product.
- Extended the Stripe subscription integration with developer-facing filter hooks.

**Programming Instructor, ShekhoShekhao** (Sep 2019 – Jun 2025, part-time)
- Taught data structures, algorithms, dynamic programming and graph theory to junior students at RMSTU.

## Selected projects

| Project | What it is | Stack |
|---|---|---|
| **Job Portal** | Hiring platform with recruiter and candidate workflows, AI resume parsing and ML-powered job recommendations | Rails, Grape, PostgreSQL, Redis, Sidekiq, Elasticsearch, TypeScript |
| **EcoSync** | Waste-management routing, cost calculation and reporting for Dhaka North City Corporation | React, TypeScript, Express, MongoDB, Redux |
| **[System Design Tutorial](https://github.com/Wasi-Ur-Rahman/System-Design-Tutorial)** ([site](https://wasi-ur-rahman.github.io)) | Open-source guide to backend and system design, written in Bengali | Markdown, GitHub Pages |

## Tech stack

- **Backend:** Ruby, Ruby on Rails, Grape, Sidekiq, Node.js, Express
- **Data:** PostgreSQL, Redis, MySQL, MongoDB, Elasticsearch
- **Frontend:** Vue.js / Nuxt, React, TypeScript
- **Cloud and DevOps:** GCP, Docker, Kubernetes, Git
- **Tools:** Claude Code, GitHub Copilot, Cursor

## Competitive programming

| Platform | Highlight |
|---|---|
| [Codeforces](https://codeforces.com/profile/Wasi_Ur) | Max rating 1641 (Expert), 2,155 problems across 268 contests |
| [LeetCode](https://leetcode.com/u/Wasi_Ur/) | Knight badge, 740 problems |
| [CodeChef](https://www.codechef.com/users/wasi_567) | Max rating 1817 |
| [ICPC](https://icpc.global/ICPCID/CKNHV5J6VI0T) | Asia Dhaka Regional twice (rank 79 in 2023); champion, RMSTU Tech Fest 2022 |

## Education

B.Sc. in Computer Science and Engineering, Rangamati Science and Technology University (2018 – 2025), CGPA 3.70/4.00
