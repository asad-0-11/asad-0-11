<h1 align="center">Hi, I'm Asad Ullah 👋</h1>

<p align="center">
  <strong>Full-Stack Engineer</strong> · TypeScript / Node · NestJS · React · Flutter<br/>
  Multi-tenant B2B SaaS · role-based portals · AI-assisted reporting · BLE / hardware integration<br/>
  <em>Remote · Gujranwala, Pakistan · UTC+5 (4–6 h overlap with EU / UK / US)</em>
</p>

<p align="center">
  <a href="mailto:asad786mehar786@gmail.com"><img src="https://img.shields.io/badge/Email-asad786mehar786%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/asad-mehar-b53295241"><img src="https://img.shields.io/badge/LinkedIn-asad--mehar-0077B5?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/asad-0-11"><img src="https://img.shields.io/badge/GitHub-asad--0--11-181717?style=flat&logo=github&logoColor=white" /></a>
</p>

---

## About

Full-stack engineer with 4+ years building and running multi-tenant B2B SaaS
platforms, role-based portals, and AI-assisted reporting for clients in the
**Netherlands, UK and USA** — fully remote.

Currently the **sole engineer on a 71-model, multi-campus school platform in
production** (NestJS · Prisma · PostgreSQL, ~420 tests, deployed on bare metal
behind Cloudflare), from data model and API through the React SPA to the server
it runs on.

> **Most of my production work lives in private client repositories.** This
> account hosts *extracted, publishable patterns* from those systems — the
> architecture, minus the client code — each with tests and CI.

---

## Extracted patterns (public, tested)

- 🧩 **[prisma-tenant-isolation](https://github.com/asad-0-11/prisma-tenant-isolation)**
  — row-level multi-tenancy as **one Prisma `$extends` query hook** instead of a
  `where: { tenantId }` you have to remember everywhere. Tests prove
  cross-tenant reads and writes return / change nothing; fails closed with no
  tenant context.

- 🛡️ **[permission-guards](https://github.com/asad-0-11/permission-guards)**
  — a **fail-closed** permission model: framework-agnostic AND / OR evaluation
  (no role-name string checks) plus a NestJS guard that **denies any route you
  forgot to decorate** instead of the usual fail-open `return true`.

- 🧱 **[multitenant-saas-starter](https://github.com/asad-0-11/multitenant-saas-starter)**
  — NestJS + Prisma starter wiring both patterns together, with JWT
  access/refresh rotation and a `TenantMembership` model. 16 tests, CI green.

- 📡 **[ble-sensor-dashboard](https://github.com/asad-0-11/ble-sensor-dashboard)**
  — Flutter BLE scanner + live telemetry charts (`flutter_reactive_ble` +
  `fl_chart`), the service-layer pattern from production field-service apps.

---

## Tech

| Category | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, Dart, Swift, PHP, SQL |
| **Frontend** | React, Next.js, Vite, SvelteKit, Tailwind, Radix UI, Redux Toolkit, TanStack Query |
| **Backend** | Node.js, NestJS, Express, Prisma, Mongoose, PostgreSQL, MongoDB, Redis, Socket.IO |
| **Mobile & device** | Flutter, React Native (Expo), SwiftUI, UIKit, BLE / CoreBluetooth, offline-first sync |
| **AI** | Gemini (vision + tool-use agents), Whisper, LangChain, RAG, agent / tool-loop design |
| **Cloud & infra** | Hetzner / Nginx / PM2, Cloudflare, GCP (Storage, Functions), Firebase, Supabase, GitHub Actions |

---

## Flagship client projects

| Project | Stack & highlights | Links |
|---|---|---|
| **Hadran Education Platform** | Node · Express · MongoDB · React 19<br>Role-based SaaS for a special-education network of 5,000+ students. Automated DOCX/PDF reporting replacing spreadsheets. | 🔗 [kenteen.org](https://kenteen.org) |
| **Elevate POS** | SvelteKit → Next.js · Supabase → MongoDB · Socket.IO<br>Points-based POS across 20+ branches — inventory, membership tiers, barcode/QR checkout, real-time multi-terminal sync. | 🔗 [kenteenplus.org](https://kenteenplus.org) |
| **TxPlus Therapy Management** | React · TypeScript · Radix UI · AI report API<br>Therapist + coordinator portals with an AI-assisted quarterly report workflow (Draft → Review → Approve). Prep time days → hours. | 🔗 [hadrantx.org](https://hadrantx.org) |
| **Student 360** | React 19 · TypeScript · dynamic form builder<br>Full student lifecycle — application portal, 11-stage admissions funnel, standardized-assessment tracking, AI IEP summaries, DOE transcripts. | 🔒 private |
| **AhMChaya Healthcare** | SwiftUI (iPad) · Express · Prisma · PostgreSQL · GCS<br>Hospital ward system with a server-side HLS transcode pipeline and a bespoke offline video cache on iOS. | 🔒 private |
| **CampusNama** | NestJS · Prisma · PostgreSQL · React 19 · Baileys · Gemini<br>71-model multi-campus school SaaS — fees/ledger engine, exams, syllabus vision extraction, payroll, WhatsApp gateway + AI agent. Sole engineer. | 🔒 private |

---

## Contact

- **Email:** [asad786mehar786@gmail.com](mailto:asad786mehar786@gmail.com)
- **LinkedIn:** [linkedin.com/in/asad-mehar-b53295241](https://www.linkedin.com/in/asad-mehar-b53295241)
- **Direct:** +92 309 6024928

<p align="center"><em>Open to remote full-time roles and B2B SaaS contracts.</em></p>
