<div align="center">

<!-- Custom Animated Hero Banner -->
<a href="https://github.com/llJandGll/portfolio">
  <img src="./assets/banner.svg" alt="Jesús Gabriel Zeballos Baldiviezo — Systems Engineer & Full-Stack Web Developer" width="100%" />
</a>

<!-- Animated Subtitle with Clean Geometric Sans-Serif Typography -->
<a href="https://github.com/llJandGll">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=600&size=19&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=720&height=42&lines=TypeScript+%C2%B7+React+19+%C2%B7+NestJS+%C2%B7+PostgreSQL;Clean+Architecture+%C2%B7+Turborepo+%C2%B7+Docker;Workflow+Automation+with+n8n+%26+Google+Workspace+APIs" alt="Animated Tech Summary" />
</a>

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jesus-zeballos-3b7484288/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Repository-6366F1?style=for-the-badge&logo=react&logoColor=white)](https://github.com/llJandGll/portfolio)
[![Email](https://img.shields.io/badge/Email-IIJandGII%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:IIJandGII@gmail.com)

</div>

---

### About Me

I am a **Systems Engineer** graduated from **Universidad Privada Domingo Savio (UPDS)**, focused on building production web applications with **TypeScript, React, NestJS, and PostgreSQL**. I combine **Clean Architecture** with **n8n workflow automation** to turn complex day-to-day business operations into fast, reliable, and maintainable software.

- **Current Focus:** Operating and scaling my own production SaaS (**MultiServices360**) while building real-time commercial systems and automated API integrations.
- **Languages:** Spanish (Native) · English (Upper-Intermediate — *Certified Advanced Level, ULI - UAJMS*).
- **Open to:** Full-Stack TypeScript / Node.js / React roles and process automation projects.

---

### Featured Production & Engineering Projects

#### 1. [MultiServices360 — Commercial SaaS & Live Bank Reconciliation](https://github.com/MultiServices360/Multiservices360_software)
> **Own Business in Production** · Full-Stack Monorepo (`2025 – Present`)

End-to-end SaaS platform built and operated daily to manage digital product sales, multi-slot shared licenses, master Gmail catalogs, and real-time monthly cash/bank reconciliation.

- **Architecture:** Decoupled **Clean Architecture** (`domain`, `application`, `infrastructure`, `interface`) inside a **Turborepo** monorepo with shared **Zod** contracts (`@ms360/shared`).
- **Engineering Highlights:** Serializable **Prisma** transactions for atomic multi-slot license migrations, automated daily renewal scheduler (`@nestjs/schedule`), COGS & projected bank balance calculation, and RBAC (`ADMIN` / `OPERATOR`) with HTTP-only JWT cookies.
- **Stack:** `React 19` · `TypeScript` · `Tailwind CSS` · `TanStack Query` · `Zustand` · `Recharts` · `NestJS 11` · `Prisma ORM 7` · `PostgreSQL` · `Turborepo` · `GitHub Actions`

<br />

#### 2. Embutidos Coquito — Full-Stack POS & Real-Time Operations ([Backend](https://github.com/UniversityDegreeProject/Coquito-Backend) · [Frontend](https://github.com/UniversityDegreeProject/Coquitos-Dashboard))
> **University Degree Project** · Real-Time Point of Sale & Inventory Platform

Full-stack POS and administrative dashboard designed to digitize counter sales, perishable batch inventory, shift cash-register audits, and multi-terminal synchronization.

- **Architecture:** Clean-layered REST API & WebSocket server (**Express 5** + **Socket.IO**) paired with a feature-modular **React 19** frontend with debounced cache invalidation.
- **Engineering Highlights:** Variable-weight & batch-tracked inventory (`ProductBatch` / `StockMovement`), atomic QR checkout with **Libélula** payment gateway (`QrCheckoutSession` idempotency to prevent overselling), shift cash-register reconciliation, and PDF/Excel report exports.
- **Stack:** `React 19` · `TypeScript` · `Tailwind CSS` · `TanStack Query` · `Zustand` · `React Hook Form` · `Zod` · `Node.js` · `Express 5` · `PostgreSQL 17` · `Prisma ORM` · `Socket.IO` · `JWT` · `Resend` · `Docker`

<br />

#### 3. [Personal Engineering Portfolio — Bento Grid & Serverless Contact](https://github.com/llJandGll/portfolio)
> **Frontend + Serverless Architecture** · React 19 & Netlify Functions

Bento Grid developer portfolio built with continuous atmospheric lighting across Light/Dark modes, interactive case-study modals, 1:1 skill-to-project alignment, and a serverless **Resend** email pipeline.

- **Engineering Highlights:** Strictly typed data layer (`src/data/`), self-hosted fonts & SVGs, reduced-motion-resilient scroll interpolation, anti-scraper email assembly, and typed **Netlify Functions** (`shared/contact.ts`).
- **Stack:** `React 19` · `TypeScript` · `Vite 7` · `Tailwind CSS v4` · `Framer Motion` · `Netlify Functions` · `Resend`

<br />

#### 4. Automated Workflows & API Integrations (`n8n`)
> **Process Automation** · Unattended Operations

Workflows orchestrating webhooks, corporate email, and spreadsheets with **OAuth 2.0** over **Google Workspace APIs**, structured error handling, and full operational traceability.

- **Stack:** `n8n` · `Google Workspace APIs` · `OAuth 2.0` · `HTTP / Webhooks`

<details>
<summary><strong>More Engineering & Architecture Labs</strong></summary>

- **[NOC — Network Operation System](https://github.com/llJandGll/09-NOC-network-operation-system):** Service availability monitor built with `TypeScript`, `Node.js`, Clean Architecture, and DDD principles.
- **[Apidex](https://github.com/llJandGll/10-NestJs-Apidex):** REST API built with `NestJS`, `TypeScript`, `MongoDB`, and `Docker`.
- **[Serverless Railway Backend](https://github.com/llJandGll/07-Serverless-Railway-Backend):** Serverless `TypeScript` backend exploration deployed on Railway.

</details>

---

### Tech Stack

<table>
  <tr>
    <td valign="top" width="33%">
      <strong>Frontend</strong><br /><br />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" />
      <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white" alt="Zustand" />
      <img src="https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white" alt="React Hook Form" />
      <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" />
      <img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square&logo=chartdotjs&logoColor=white" alt="Recharts" />
    </td>
    <td valign="top" width="33%">
      <strong>Backend & Databases</strong><br /><br />
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
      <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Prisma_ORM-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
      <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
      <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
      <img src="https://img.shields.io/badge/Clean_Architecture-6366F1?style=flat-square&logo=buffer&logoColor=white" alt="Clean Architecture" />
    </td>
    <td valign="top" width="34%">
      <strong>Tools & Automation</strong><br /><br />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white" alt="Turborepo" />
      <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
      <img src="https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white" alt="Resend" />
      <img src="https://img.shields.io/badge/OAuth_2.0-3B82F6?style=flat-square&logo=auth0&logoColor=white" alt="OAuth 2.0" />
      <img src="https://img.shields.io/badge/Google_Workspace-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Workspace APIs" />
      <img src="https://img.shields.io/badge/HTTP_%2F_Webhooks-18181B?style=flat-square&logo=fastapi&logoColor=white" alt="HTTP Webhooks" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
    </td>
  </tr>
</table>

---

### GitHub Metrics & Activity

<div align="center">
  <img src="https://github-readme-streak-stats.demolab.com/?user=llJandGll&theme=transparent&hide_border=true&ring=6366F1&fire=22D3EE&currStreakLabel=6366F1&sideLabels=71717A&dates=71717A&currStreakNum=A1A1AA&sideNums=A1A1AA" alt="GitHub Streak" />
  <br />
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=llJandGll&theme=tokyo-night&bg_color=09090B&color=A5B4FC&line=6366F1&point=22D3EE&area=true&hide_border=true" alt="GitHub Activity Graph" width="100%" />
</div>

<img src="./assets/footer.svg" alt="Footer Wave" width="100%" />
