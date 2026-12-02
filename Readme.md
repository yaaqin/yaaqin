# Hi there 👋, I'm Yaaqin

**Fullstack Engineer** — 3+ years building production web apps for real businesses: hotel & property management platforms, engineering tools for oil & gas, and ERP-adjacent systems.

- 🏦 Built **[Duit](https://yaaqin.xyz/portfolio/duit)** solo: a simulated digital bank, end to end (Go core banking, web, mobile, payment gateway)
- 🛢️ Building **engineering software for oil & gas**: an **ESP well design tool** (React + Three.js) for petroleum engineers
- 🏨 Building a **hotel/property management platform** (NestJS + Next.js)
- 🐹 Writing **Go** for money-critical backends: double-entry ledgers, idempotent APIs, sqlc + pgx
- 💬 Ask me about **Go, Next.js, NestJS, TypeScript, PostgreSQL, system design for fintech**
- 📫 Reach me: [LinkedIn](https://linkedin.com/in/yaaqin) · [Portfolio](https://yaaqin.xyz)

## 🏦 Spotlight: Duit, a simulated digital bank

A digital-banking ecosystem I designed and built solo. Most "banking app" demos stop at a balance screen. Duit goes after the hard parts: money that must never appear or vanish because of a bug, double clicks and retries, crashes mid-payroll, and insiders approving their own transactions.

- **Go core-banking API** with a **double-entry ledger** whose invariants are enforced by PostgreSQL itself
- **Idempotent money paths** and **race-safe four-eyes approvals** (maker → approver → releaser)
- **DPAY payment gateway**: QRIS & Virtual Account with signed webhooks and a sandbox
- **Channels**: retail mobile app + TOTP token app (Flutter), corporate internet banking, 7-role back office, mock government registry for KYC/KYB
- **8 apps · ~164 endpoints · 46 tables across 7 schemas · 205+ tests**

🔗 [Case study](https://yaaqin.xyz/portfolio/duit) · [Live demo](https://dcor-duit.yaaqin.xyz) · [Video walkthrough](https://www.youtube.com/watch?v=ySvsjoaBxzI)

> Simulation only: all data is fictional, no real money or payment networks involved.

## 🛢️ Spotlight: ESP Well Design Tool

A web-based engineering tool for designing **Electric Submersible Pump (ESP)** systems, built for an oil & gas client.

- **3D wellbore schematics**: interactive well and ESP string visualization with Three.js
- **IPR curve analysis**: inflow performance charts so engineers can evaluate well deliverability
- **Domain-heavy UI**: complex engineering inputs and charts (Chart.js) built for petroleum engineers

## 🛠️ Tech Stack

**Frontend & Mobile**

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-black?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/-Flutter-02569B?logo=flutter&logoColor=white)
![Three.js](https://img.shields.io/badge/-Three.js-000000?logo=threedotjs&logoColor=white)
![Chart.js](https://img.shields.io/badge/-Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![TanStack Query](https://img.shields.io/badge/-TanStack%20Query-FF4154?logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/-Zustand-433E38?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind-38B2AC?logo=tailwindcss&logoColor=white)

**Backend**

![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/-Drizzle%20ORM-C5F74F?logo=drizzle&logoColor=black)

**Infra & Tools**

![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/-Nginx-009639?logo=nginx&logoColor=white)
![MinIO](https://img.shields.io/badge/-MinIO-C72E49?logo=minio&logoColor=white)
![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?logo=jenkins&logoColor=white)
![Sui](https://img.shields.io/badge/-Sui-4DA2FF?logo=sui&logoColor=white)
![GitLab](https://img.shields.io/badge/-GitLab-FC6D26?logo=gitlab&logoColor=white)

## 🚀 Featured Work

| Project | Stack | Notes |
|---|---|---|
| 🏦 [**Duit**](https://yaaqin.xyz/portfolio/duit) | Go · PostgreSQL · sqlc · Next.js · Flutter | Solo: simulated digital bank with double-entry ledger, corporate banking, back office, QRIS/VA gateway. [Live demo](https://dcor-duit.yaaqin.xyz) |
| 🛢️ **ESP Well Design Tool** | React · TypeScript · Three.js · Chart.js | Client work (oil & gas): 3D wellbore schematics and IPR curve analysis for petroleum engineers |
| 🏨 **Hotel/Property Management Platform** | NestJS · Next.js · Drizzle · PostgreSQL | Client work: bookings, dynamic room pricing engine, rate calendars, payment settings |
| 🏝️ [**next-hotels**](https://github.com/yaaqin/next-hotels) | Next.js · Sui | Hotel booking app with on-chain payment via Sui blockchain |

> 💼 Most of my client work lives in private repos (GitHub & [GitLab](https://gitlab.com/yaaqin)). Happy to walk through architecture and code samples on request.

## 📊 GitHub Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=yaaqin&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yaaqin&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" />
</p>

---

<p align="center">
  <a href="https://yaaqin.xyz">🌐 yaaqin.xyz</a> ·
  <a href="https://linkedin.com/in/yaaqin">💼 LinkedIn</a> ·
  <a href="https://gitlab.com/yaaqin">🦊 GitLab</a>
</p>
