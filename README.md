<div align="center">

# RIPON MONDAL

**FULL STACK DEVELOPER** · Bangladesh

I build web applications across the stack — from thoughtful interfaces and role-based workflows to REST APIs, data models, and deployment.

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-111827?style=flat-square&logo=vercel&logoColor=white)](https://riponmondalbd.vercel.app/)
[![GitHub](https://img.shields.io/badge/GITHUB-111827?style=flat-square&logo=github&logoColor=white)](https://github.com/riponmondalbd)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/riponmondalbd)
[![Email](https://img.shields.io/badge/EMAIL-6B7280?style=flat-square&logo=gmail&logoColor=white)](mailto:contact.riponmondal@gmail.com)

</div>

---

## 01 / The stack

A full-stack application is a set of connected responsibilities. This is the path I design for: each layer has a clear job and a clear boundary.

```mermaid
flowchart LR
    U(["USER"])
    UI["PRESENTATION<br/>Web · responsive UI"]
    API["APPLICATION<br/>Routes · business rules · auth"]
    DATA[("DATA<br/>Models · persistence")]
    EXT["INTEGRATIONS<br/>Files · email · external APIs"]
    SHIP["DELIVERY<br/>Tests · CI · deployment"]

    U --> UI --> API --> DATA
    API <--> EXT
    API --> SHIP

    classDef user fill:#172554,stroke:#60a5fa,color:#eff6ff,stroke-width:2px
    classDef layer fill:#111827,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef data fill:#422006,stroke:#f59e0b,color:#fffbeb,stroke-width:1.5px
    classDef ship fill:#14532d,stroke:#84cc16,color:#f0fdf4,stroke-width:2px
    class U user
    class UI,API,EXT layer
    class DATA data
    class SHIP ship
```

**Technology toolkit**

| Responsibility | Technologies |
|---|---|
| **Frontend** | HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS, Redux |
| **Backend** | Node.js, Express |
| **Data & services** | PostgreSQL, MongoDB, MySQL, Prisma, Firebase, Cloudinary |
| **Tools & delivery** | Git, GitHub, Docker, Postman, Figma, Vercel |

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,nextjs,tailwind,redux,nodejs,express,postgres,mongodb,mysql,prisma,firebase,cloudinary,git,github,docker,postman,figma,vercel" alt="Technology logos: HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS, Redux, Node.js, Express, PostgreSQL, MongoDB, MySQL, Prisma, Firebase, Cloudinary, Git, GitHub, Docker, Postman, Figma and Vercel" />
</p>

## 02 / Inside a build

A project is more than a collection of screens. It is a connected system that turns a real need into a dependable outcome.

```mermaid
flowchart TD
    P["01 · PROBLEM<br/>Who needs what, and why?"]
    R["02 · REQUIREMENTS<br/>Flows · rules · edge cases"]
    D["03 · DESIGN<br/>UX · architecture · data model"]
    I["04 · IMPLEMENT<br/>UI · API · integrations"]
    Q["05 · QUALITY<br/>Tests · security · accessibility"]
    L["06 · RELEASE & LEARN<br/>Deploy · observe · improve"]

    P --> R --> D --> I --> Q --> L
    Q -. "Gaps found" .-> D

    classDef start fill:#172554,stroke:#60a5fa,color:#eff6ff,stroke-width:2px
    classDef stage fill:#111827,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef finish fill:#14532d,stroke:#84cc16,color:#f0fdf4,stroke-width:2px
    class P start
    class R,D,I,Q stage
    class L finish
```

| Build layer | Questions to resolve |
|---|---|
| **Problem & users** | What problem matters? Who uses the system? What does success look like? |
| **Experience & rules** | What can each user do? Which states, validations, and edge cases exist? |
| **Architecture & data** | What are the boundaries? Where does each piece of data live? |
| **Implementation** | How do the interface, API, database, and external services work together? |
| **Quality & release** | How are correctness, security, accessibility, deployment, and future changes handled? |

**The principle:** understand the workflow first, design the smallest coherent system around it, then validate the whole journey—not just isolated screens.

## 03 / How I approach engineering

My approach is deliberately practical: make the problem clear, keep responsibilities explicit, and prove that the result behaves as expected.

```mermaid
flowchart TD
    A["UNDERSTAND<br/>Expected behaviour"]
    B["MAKE BOUNDARIES EXPLICIT<br/>UI · API · data · permissions"]
    C["BUILD IN SMALL SLICES<br/>One complete path at a time"]
    D{"VERIFY"}
    E["RELEASE<br/>Review · document · deploy"]
    F["INVESTIGATE<br/>Trace the cause, not the symptom"]

    A --> B --> C --> D
    D -- "Pass" --> E
    D -- "Fail" --> F --> B

    classDef work fill:#111827,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef decision fill:#422006,stroke:#f59e0b,color:#fffbeb,stroke-width:1.5px
    classDef done fill:#14532d,stroke:#84cc16,color:#f0fdf4,stroke-width:2px
    class A,B,C,F work
    class D decision
    class E done
```

**Principles I use to make decisions**

- **Clarity over cleverness** — prefer the simplest design that satisfies the real requirements.
- **Security at the boundary** — validate input and enforce authorization where the action is performed.
- **Data integrity first** — define what must remain true before changing application state.
- **Failure is part of the design** — account for invalid input, unavailable services, and unexpected states.
- **Small changes, fast feedback** — keep work reviewable and verify behaviour continuously.

## 04 / Engineering priorities

The areas I keep strengthening across projects and learning work:

- **System thinking** — translate ambiguous requirements into clear user flows, boundaries, and maintainable architecture.
- **Reliable data and APIs** — improve validation, authorization, data modelling, and predictable error handling.
- **Product-quality interfaces** — build accessible, responsive experiences with deliberate loading, empty, and error states.
- **Engineering discipline** — write testable code, review changes carefully, and keep delivery workflows repeatable.

## 05 / Coding activity

<div align="center">

<a href="https://wakatime.com/@c147a387-bdfb-4149-bf5f-56eb0432af87">
  <img src="https://wakatime.com/badge/user/c147a387-bdfb-4149-bf5f-56eb0432af87.svg" alt="Total coding time tracked by WakaTime" />
</a>

</div>

**LANGUAGE BREAKDOWN · LAST 30 DAYS**

<p align="center">
  <img src="https://wakatime.com/share/@riponmondalbd/90b55ef3-5906-4b77-af51-6bd9d34be32c.svg" width="100%" alt="WakaTime language breakdown over the last 30 days" />
</p>

**DAILY CODING ACTIVITY · LAST 30 DAYS**

<p align="center">
  <img src="https://wakatime.com/share/@riponmondalbd/23d5afeb-8973-4b14-9694-785756fd6172.svg" width="100%" alt="WakaTime daily coding activity over the last 30 days" />
</p>

## 06 / Find me around the web

[Portfolio](https://riponmondalbd.vercel.app/) · [GitHub repositories](https://github.com/riponmondalbd?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/riponmondalbd) · [WakaTime](https://wakatime.com/@riponmondalbd) · [Email](mailto:contact.riponmondal@gmail.com)

<div align="center">

### A random developer quote

<img src="https://github-readme-quotes-bay.vercel.app/quote?theme=default&animation=grow_out_in" width="100%" alt="Random developer quote" />

</div>
