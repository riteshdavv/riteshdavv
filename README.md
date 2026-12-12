# Ritesh Kumar Singh | GSoC'25 Contributor

**Full-Stack & Real-Time Systems Engineer · Google Summer of Code '25 Contributor @ Drupal**

I build scalable web applications, real-time AI/voice systems, and developer tools: from sandboxed code-execution backends and WebRTC voice agents to local-first browser extensions and open-source CMS integrations.

- B.E. in Electronics & Telecommunication at **IET, DAVV Indore** (2023 – 2027)
- Open Source Contributor — **Google Summer of Code 2025 (Drupal Association)**
- Focused on **TypeScript, Python, Distributed Queues, Real-Time WebRTC/WebSockets, and AI Agents**

<p>
  <a href="https://riteshsingh.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/-%F0%9F%8C%90_Portfolio-1E293B?style=flat-square"></a>
  <a href="https://linkedin.com/in/riteshdavv/"><img alt="LinkedIn" src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/riteshdavv"><img alt="GitHub" src="https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="mailto:ritesh.davv@gmail.com"><img alt="Email" src="https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## 🏆 Open Source Experience

### Google Summer of Code 2025 — Drupal Association (May 2025 – Aug 2025)
**Appwrite Integration Module for Drupal** · [GitHub Repo](https://github.com/riteshdavv/drupal-appwrite) · [GSoC Archive](https://summerofcode.withgoogle.com/archive/2025/projects/5QrB2MPf) · [Project Report](https://gist.github.com/riteshdavv/a4530c8e44162db6a3e3ac64ab8c3b25)

- Built a secure, extensible Drupal module bridging Drupal with **Appwrite** (open-source BaaS) for authentication, file storage, and document databases.
- Implemented **OAuth 2.0** login flows (GitHub & Google) for cross-platform onboarding.
- Integrated Appwrite's **Storage Bucket API** with Drupal's media system (scoped access control) and document database for structured content.
- Wrote **PHPUnit** test suites using mocks/stubs so core integration logic is verified without requiring a live Appwrite server.

---

## Featured Projects

### 1. Zekko — Gamified 3D Competitive Debugging & Coding Arena
[Live Demo](https://zekko.vercel.app) · [Source Code](https://github.com/riteshdavv/zekko-game)

> Multiplayer web game where developers compete to fix real code bugs inside a 3D spacecraft arena.

- **Real-Time Gameplay:** 1v1 ranked duels (Elo ratings, replays), co-op debugging, and tournaments built with **Socket.IO** and **JWT**, plus GitHub repo imports with automated secret scanning.
- **Sandboxed Auto-Grader:** **BullMQ + Redis** job queue executing untrusted submissions against **Vitest** in isolated workers with timeouts, output caps, and sanitized paths/env (**Docker Compose**).
- **3D & AI Experience:** **Next.js 15**, **React 19**, **Three.js / React Three Fiber**, **Monaco Editor**, and a 4-tier AI debugging assistant (**Gemini / OpenAI APIs**).

---

### 2. Recruit AI — Voice-Enabled AI Recruitment System
[Live Demo](https://recruit-ai-system.vercel.app) · [Source Code](https://github.com/riteshdavv/ai-recruitment-system)

> End-to-end hiring platform where recruiters create AI-run voice interviews and candidates complete them live in the browser.

- **Real-Time Voice Agent:** Built with **Python**, **LiveKit (WebRTC, Agents SDK)**, **Deepgram (STT/TTS)**, **Groq**, and **Silero VAD** for natural interruption handling and adaptive follow-up questions (with **Vapi / OpenRouter** fallbacks).
- **Automated Screening:** Parses PDF resumes (`unpdf` + LLM), generates tailored questions, outputs structured JSON candidate scores, and exports CSV reports.
- **Multi-Portal Platform:** Separate recruiter, candidate, and admin portals backed by **Next.js**, **Supabase (PostgreSQL)**, and automated email workflows (**Nodemailer**).

---

### 3. Slack Memory — Local-First Chrome Extension
[Live Demo](https://riteshsingh.vercel.app/slackmemory) · [Source Code](https://github.com/riteshdavv/slackmemory)

> Chrome Extension (Manifest V3) for instant, offline-capable file search across multiple Slack workspaces.

- Implemented concurrent multi-workspace **Slack OAuth 2.0** via `chrome.identity`.
- Built background file syncing over the **Slack REST API** with batched requests into a local-first **IndexedDB (Dexie.js)** store.
- **Stack:** TypeScript, React, Chrome Extensions (MV3), Tailwind CSS.

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Frontend & 3D** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js_%2F_R3F-000000?style=flat-square&logo=threedotjs&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black) ![Chrome Extensions](https://img.shields.io/badge/Chrome_Extensions_(MV3)-4285F4?style=flat-square&logo=googlechrome&logoColor=white) ![Monaco Editor](https://img.shields.io/badge/Monaco_Editor-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) ![Recoil](https://img.shields.io/badge/Recoil-3578E5?style=flat-square&logo=recoil&logoColor=white) |
| **Backend & APIs** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![BullMQ](https://img.shields.io/badge/BullMQ-CC2927?style=flat-square&logo=redis&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-EB5424?style=flat-square) ![Drupal](https://img.shields.io/badge/Drupal-0678BE?style=flat-square&logo=drupal&logoColor=white) |
| **AI & Real-Time** | ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white) ![LiveKit](https://img.shields.io/badge/LiveKit-0F172A?style=flat-square) ![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=flat-square&logoColor=black) ![Silero VAD](https://img.shields.io/badge/Silero_VAD-4B5563?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square) ![Vapi](https://img.shields.io/badge/Vapi-111827?style=flat-square) ![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white) |
| **Data & Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Appwrite](https://img.shields.io/badge/Appwrite-FD366E?style=flat-square&logo=appwrite&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![IndexedDB](https://img.shields.io/badge/IndexedDB_(Dexie.js)-1E293B?style=flat-square) |
| **Infra & Testing** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=php&logoColor=white) |

---

Thanks for stopping by! Feel free to connect with me or explore my repositories.
