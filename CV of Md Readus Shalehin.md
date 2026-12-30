# MD READUS SHALEHIN

Dhaka, Bangladesh | +880 1770-207576 | [readusshalehin22@gmail.com](mailto:readusshalehin22@gmail.com)  
[LinkedIn](https://www.linkedin.com/in/md-readus-shalehin/) | [GitHub](https://github.com/ArianThehunter)

---

## Summary

Computer Science graduate from Brac University (2026), working across AI, full stack development, and business analytics. Co-author of an IEEE conference paper on explainable machine learning, with a defended thesis on dyslexia screening. Built and deployed three full stack applications end to end across Next.js and Laravel, SvelteKit and FastAPI, and SvelteKit and Supabase, covering REST API design, authentication and role-based authorization, relational database modeling, automated testing, and containerized deployment. Familiar with Agile/Scrum SDLC practices. Comfortable with HTML, CSS, JavaScript, and TypeScript beyond the framework layer, with working knowledge of Git and Docker. Coordinated cross functional teams through club leadership and a national AI hackathon.

---

## Skills

- **Languages:** JavaScript, TypeScript, PHP, Python, SQL, HTML, CSS
- **AI and Data Science:** machine learning, deep learning, predictive modeling (Scikit-Learn), anomaly detection, explainable AI (SHAP), model evaluation, data pipelines
- **Business Analytics:** business intelligence, KPI reporting, data visualization, requirements gathering, advanced Excel
- **Frontend:** React, Next.js (App Router), Svelte, SvelteKit, Tailwind CSS, shadcn/ui
- **Backend:** Laravel, PHP, Python, FastAPI, Flask, Node.js, Django, RESTful API design (versioned), JWT and Sanctum authentication, role-based authorization (RBAC)
- **Databases:** PostgreSQL, MySQL, Supabase (row-level security), SQL, SQLAlchemy (asyncio), Alembic migrations, MongoDB fundamentals
- **Testing:** PHPUnit, pytest, Pest, Vitest, Playwright (end to end)
- **Tools and Platforms:** Git, GitHub, Docker, Docker Compose, Redis, Celery, GitHub Actions, Google Cloud, Vercel, Render, Figma
- **Process:** Agile/Scrum SDLC, technical documentation

---

## Research

### Explainable Dual-Model Framework for Rainfall Anomaly Detection using SHAP-Enhanced Machine Learning
**Co-author** | Proceedings of IEEE ICECA 2025 | [DOI: 10.1109/ICECA66444.2025.11383488](https://doi.org/10.1109/ICECA66444.2025.11383488)

- Combined Isolation Forest and an Autoencoder to detect anomalies in monthly rainfall data from Rajshahi (1980 to 2024), reaching 92% precision, 95% recall, and a 94% F1-score.
- Used SHAP to explain which seasonal and time-lag features drive each anomaly.

### Development and Web-Based Implementation of BADSQ: A Bangla Dyslexia Screening Instrument for Adolescents, with Preliminary Machine Learning Classification
**Undergraduate thesis, team of four** | Defended 2026, conference paper in preparation | [Platform code](https://github.com/ArianThehunter/BADSQ)  
**Technologies:** React, TypeScript, Vite, Supabase (PostgreSQL, Storage, Auth)

- Designed, built, and deployed the self-administered web platform, and contributed to the literature review, data collection, and documentation.
- As a team, collected data from 151 students in classes 6 to 8, with audio recording, response timing, and row-level security on every table.
- The study compared logistic regression, random forest, and XGBoost with rule-based screening; the models reached an AUC of 0.79 to 0.82 on the extended criterion (16 positive cases).

---

## Projects

### BashaBari
**Technologies:** Next.js 16, React 19, TypeScript, Laravel 13, PostgreSQL, Redis, Docker, PHPUnit  
**Description:** Property operations and financial management SaaS for landlords in Bangladesh.  
**Live Demo:** [https://basha-bari-management.vercel.app/](https://basha-bari-management.vercel.app/)

- Consolidated rent collection, tenant lifecycle, utility billing, maintenance, and financial reporting into one platform, by splitting the system into a Next.js 16 (App Router) frontend and a Laravel 13 REST API backend.
- Modeled a role-based authorization system for owners, caretakers, accountants, and tenants, with permissions enforced on each route, by securing a versioned REST API (`/api/v1`) with Laravel Sanctum SPA authentication.
- Reduced regression risk with a PHPUnit suite covering payments, concurrency, and tenant isolation, run against PostgreSQL in CI alongside type checking, linting, and build checks for the frontend.

### SME Insight Hub
**Technologies:** SvelteKit, TypeScript, FastAPI, PostgreSQL, Tesseract OCR, Docker, GitHub Actions  
**Live Demo:** [https://sme-insight-hub.vercel.app](https://sme-insight-hub.vercel.app)

- Replaced manual, spreadsheet-based reporting for small and medium enterprises with a single automated dashboard view, by building a SvelteKit frontend on a FastAPI service layer backed by a normalized PostgreSQL schema.
- Turned business documents into usable data, by adding OCR in English and Bengali and validated CSV and XLSX imports.
- Protected business data with JWT access tokens, rotating refresh tokens, rate limiting, and tenant isolation, covered by integration tests against a real PostgreSQL database.

### PerfumeDecantsBD
**Technologies:** SvelteKit, TypeScript, Supabase (PostgreSQL, Storage, Auth), Tailwind CSS, Vercel  
**Description:** E-commerce web application for perfume decants, with guest checkout, order tracking, and an admin dashboard.  
**Live Demo:** [https://perfumedecantsbd.vercel.app/](https://perfumedecantsbd.vercel.app/)

- Let customers order without an account while giving store staff one place to manage products, categories, orders, and settings, by building guest checkout and an admin dashboard on Supabase.
- Prevented unauthorized inventory or order changes, by separating customer and admin permissions in the database with PostgreSQL row-level security policies.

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
**Duration:** Jan 2022 to Oct 2026

- **Thesis:** BADSQ, a Bangla dyslexia screening instrument for adolescents (see Research).
- **Core coursework:** Software Engineering, Artificial Intelligence, Machine Learning, Data Analytics, Database Systems, Algorithms

---

## Leadership and Activities

### Director of Strategic Planning | Robotics Club of Brac University
**Duration:** 2023 to 2024

- Coordinated a national scale technical competition with over 200 participants and multiple cross functional teams, owning event logistics and resource allocation end to end.
- Developed strategic roadmaps aligning club initiatives with university objectives.

### Top 30 Team (Nationwide) | SOLVIO AI Hackathon Bangladesh 2025
- Advanced to the top 30 teams nationwide by designing and pitching an operational AI solution under strict deadlines.

---

## Certifications

- **Small and Medium Enterprise Business Planning and Strategy**, SME Foundation and BRAC Business School, Brac University, 2026

---

## Languages

Bangla (native), English (professional), Hindi (conversational)
