# MD READUS SHALEHIN

Dhaka, Bangladesh | +880 1770-207576 | [readusshalehin22@gmail.com](mailto:readusshalehin22@gmail.com)  
[LinkedIn](https://www.linkedin.com/in/md-readus-shalehin/) | [GitHub](https://github.com/ArianThehunter)

---

## Summary

Computer Science graduate from Brac University (2026). Built and deployed three full stack applications end to end across React/Next.js and Laravel as well as Svelte and FastAPI, covering REST API design, authentication and role-based authorization, relational database modeling, background job processing, automated testing, and containerized deployment. Familiar with Agile/Scrum SDLC practices. Comfortable with HTML, CSS, JavaScript, and TypeScript beyond the framework layer, with working knowledge of Git and Docker. Coordinated cross functional teams through club leadership and a national AI hackathon.

---

## Skills

- **Languages:** JavaScript, TypeScript, PHP, Python, SQL, HTML, CSS
- **Frontend:** React, Next.js (App Router), Svelte, SvelteKit, Tailwind CSS, shadcn/ui
- **Backend:** Laravel, PHP, Python, FastAPI, Django, RESTful API design (versioned), JWT and Sanctum authentication, role-based authorization (RBAC)
- **Databases:** PostgreSQL, SQL, SQLAlchemy (asyncio), Alembic migrations, MongoDB fundamentals
- **Testing:** Pest, Vitest, Playwright (end to end)
- **Tools and Platforms:** Git, GitHub, Docker, Docker Compose, Redis, Celery, Vercel, Render
- **Process:** Agile/Scrum SDLC, requirements gathering, KPI reporting, data visualization, advanced Excel

---

## Projects

### BashaBari
**Technologies:** Next.js 15, TypeScript, Laravel 11, PostgreSQL, Redis, Pest, Vitest, Playwright  
**Description:** Property operations and financial management SaaS for landlords in Bangladesh.  
**Live Demo:** [https://basha-bari-management.vercel.app/](https://basha-bari-management.vercel.app/)

- Consolidated rent collection, tenant lifecycle, utility billing, maintenance, and financial reporting into one platform, by splitting the system into a Next.js 15 (App Router) frontend and a Laravel 11 REST API backend.
- Modeled a role-based authorization system for landlords, tenants, and staff, measured by a documented RBAC and permission model, by securing a versioned REST API (`/api/v1`) with Laravel Sanctum SPA authentication.
- Reduced regression risk across frontend and backend, measured by test coverage at three layers, by adopting Pest for backend tests, Vitest for frontend unit tests, and Playwright for end-to-end tests.

### SME Insight Hub
**Technologies:** SvelteKit, TypeScript, FastAPI, PostgreSQL, Celery, Redis, Docker  
**Live Demo:** [https://sme-insight-hub.vercel.app](https://sme-insight-hub.vercel.app)

- Replaced manual, spreadsheet-based reporting for small and medium enterprises with a single automated dashboard view, by building a SvelteKit frontend on a FastAPI service layer backed by a normalized PostgreSQL schema.
- Kept the main request path fast during report generation, measured by moving DOCX and XLSX export jobs off the request-response cycle, by offloading them to Celery workers with Redis as the message broker.

### PerfumeDecantsBD
**Technologies:** Svelte, FastAPI, PostgreSQL, JWT, Docker, Docker Compose  
**Description:** E-commerce web application for perfume decants, with a Svelte frontend and FastAPI backend.  
**Live Demo:** [https://perfumedecantsbd.vercel.app/](https://perfumedecantsbd.vercel.app/)

- Removed plaintext password storage as an attack surface, measured by all credentials being hashed at rest, by implementing JWT-based authentication with passlib's bcrypt hashing and python-jose token handling.
- Prevented unauthorized inventory or order changes, by separating customer and admin permission scopes at the API layer through role-based authorization checks.

---

## Experience

### Operations Coordinator | Global Trading
**Location:** Dhaka, Bangladesh  
**Duration:** Nov 2025 to Present

- Coordinate B2B communication with international vendors and manufacturers supporting electrical infrastructure operations, ensuring accurate technical specifications and on time delivery. This work involves gathering and translating requirements between stakeholders and engineering teams.

---

## Education

### Brac University
**Degree:** Bachelor of Science in Computer Science  
**Duration:** Jan 2022 to May 2026

- **Thesis:** Machine Learning Based Early Detection of Learning Disabilities in School Age Children.

---

## Leadership and Activities

### Director of Strategic Planning | Robotics Club of Brac University
- Coordinated a national scale technical competition with over 200 participants and multiple cross functional teams, owning event logistics and resource allocation end to end.
- Developed strategic roadmaps aligning club initiatives with university objectives.

### Top 30 Team (Nationwide) | SOLVIO AI Hackathon Bangladesh
- Advanced to the top 30 teams nationwide by designing and pitching an operational AI solution under strict deadlines.

---

## Certifications

- **Small and Medium Enterprise Business Planning and Strategy**, SME Foundation and BRAC Business School, Brac University, 2026
