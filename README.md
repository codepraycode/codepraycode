<a href="https://codepraycode.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
    <img alt="Precious Olusola, AI software engineer: I build smart software that solves real problems." src="assets/banner-light.png" />
  </picture>
</a>

<p>
  <a href="https://codepraycode.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/codepraycode/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://docs.google.com/document/d/1QptSYKa2e3M7xk-DPDG-5qw2syPmh97HkA31vKJaDCA/edit?usp=sharing"><img alt="Résumé" src="https://img.shields.io/badge/Résumé-4285F4?style=for-the-badge&logo=google-docs&logoColor=white" /></a>
  <a href="mailto:preciousbusiness10@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

I build AI products end to end: the model, and everything around it that makes it dependable. I want to be able to take any idea and turn it into a working, intelligent product: on the web, on a phone, on a desktop, or on a piece of hardware. Everything below is the groundwork.

## Where I'm going

- **AI that holds up in production:** agents, retrieval and structured extraction, plus the evaluation work that shows whether an AI feature actually works.
- **Beyond the screen:** on-device models, embedded systems and hardware, so smart software can live where the problem is.
- **Products people use:** whatever the platform, real users and real problems solved.

I haven't built the thing that defines this yet. I'm building toward it in the open.

## What I've built

### [receipt-ocr-ng](https://www.npmjs.com/package/receipt-ocr-ng)

![AI](https://img.shields.io/badge/AI-0f766e?style=flat-square) ![Fintech](https://img.shields.io/badge/Fintech-d97706?style=flat-square) ![Open source](https://img.shields.io/badge/Open_source-475569?style=flat-square)

AI receipt reader for Nigerian fintech apps. Turns a photo of an OPay, PalmPay, Kuda, Moniepoint or bank receipt into structured JSON (amount, sender, recipient, reference, date, status) using a vision model on Groq. Published on npm. Demo: [dispacc-ocr.vercel.app](https://dispacc-ocr.vercel.app)

### Picsort

![AI](https://img.shields.io/badge/AI-0f766e?style=flat-square) ![Computer vision](https://img.shields.io/badge/Computer_vision-7c3aed?style=flat-square)

Sorts a large photo collection by the people in it, so everyone can find every photo they appear in. Face embeddings with InsightFace, HDBSCAN to group faces into people, and a FAISS index to find every photo of a person. Co-built.

### BCDees

![Fintech](https://img.shields.io/badge/Fintech-d97706?style=flat-square) ![Backend](https://img.shields.io/badge/Backend-2563eb?style=flat-square)

Safer naira exchange for Nigerians in the diaspora. The naira is locked in escrow, the foreign currency moves outside the app, and the naira is released only when the user confirms it arrived. BCDees never holds foreign currency itself. Built on Node.js, Prisma and PostgreSQL, with BullMQ workers for transactions, KYC and reconciliation, real-time chat and dispute handling. Integrates Paystack and Veriff.

### Hivark

![Proptech](https://img.shields.io/badge/Proptech-db2777?style=flat-square) ![Mobile](https://img.shields.io/badge/Mobile-0891b2?style=flat-square)

Rent-saving and property operations for Nigerian renters. Tenants save toward a yearly rent monthly, landlords get payouts, caretakers close maintenance jobs with photo proof. Hivark never holds funds itself. Expo / React Native app, plus an Express, Prisma, PostgreSQL and Redis API.

### [Movio](https://movioapp.vercel.app)

![Mobility](https://img.shields.io/badge/Mobility-16a34a?style=flat-square) ![GPS + NFC](https://img.shields.io/badge/GPS_%2B_NFC-475569?style=flat-square)

Smart campus transport for FUTA. Real-time GPS tracking and NFC tap-to-pay across the campus shuttle, keke and cab. Started as my final-year project, validated with a student survey and waitlist.

### [OracleSage](https://cf-ai-oraclesage.pages.dev)

![AI](https://img.shields.io/badge/AI-0f766e?style=flat-square) ![Cloudflare edge](https://img.shields.io/badge/Cloudflare_edge-f38020?style=flat-square)

AI Bible Q&A. Verse-grounded answers using Llama 3.3 on Workers AI, with conversation memory in KV.

### [RCF FUTA ICT](https://ict.rcffuta.com)

![Community](https://img.shields.io/badge/Community-9333ea?style=flat-square) ![Leadership](https://img.shields.io/badge/Leadership-475569?style=flat-square)

Digital systems for a 1,000+ member fellowship. As ICT coordinator I lead the fellowship's apps: member management, yearbook, library and internal email.

## How I work

- I find the root cause before I fix anything, and prove the fix with a test or a reproduction.
- I design for failure: retries, idempotency, graceful shutdown, and no surprises on money paths.
- I keep things simple and write down why decisions were made.

## Stack

<p>
  <img alt="TypeScript, Node.js, Express, Next.js, React, Tailwind CSS, PostgreSQL, Prisma, Redis, Docker" src="https://skillicons.dev/icons?i=ts,nodejs,express,nextjs,react,tailwind,postgres,prisma,redis,docker" />
  <br />
  <img alt="Python, Flask, Supabase, Cloudflare, Vercel, AWS, Git, Rust, Arduino" src="https://skillicons.dev/icons?i=python,flask,supabase,cloudflare,vercel,aws,git,rust,arduino" />
</p>

**Also:** Expo / React Native and BullMQ. **AI:** LLM APIs (Groq, Cloudflare Workers AI), vision models, structured extraction, face embeddings and clustering. Learning Rust.

## Open to

Collaborations on products that solve real problems, especially where AI does the hard part. I work full-time as a software engineer at BCDees. [Email me](mailto:preciousbusiness10@gmail.com).
