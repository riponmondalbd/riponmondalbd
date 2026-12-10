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

Not a badge collection — this is how I think about the tools in a full-stack build.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 / THE INTERFACE</strong><br />
      <sub>Turn user journeys into responsive screens.</sub><br /><br />
      <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,nextjs,tailwind,redux" alt="HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS and Redux" /><br />
      <sub>HTML · CSS · JavaScript · TypeScript · React · Next.js · Tailwind · Redux</sub>
    </td>
    <td width="50%" valign="top">
      <strong>02 / THE APPLICATION</strong><br />
      <sub>Turn actions into validated, permission-aware operations.</sub><br /><br />
      <img src="https://skillicons.dev/icons?i=nodejs,express" alt="Node.js and Express" /><br />
      <sub>Node.js · Express</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 / THE DATA</strong><br />
      <sub>Model information so the application can trust and retrieve it.</sub><br /><br />
      <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,prisma" alt="PostgreSQL, MongoDB, MySQL and Prisma" /><br />
      <sub>PostgreSQL · MongoDB · MySQL · Prisma</sub>
    </td>
    <td width="50%" valign="top">
      <strong>04 / THE INTEGRATIONS & DELIVERY</strong><br />
      <sub>Connect external services and move changes safely to production.</sub><br /><br />
      <img src="https://skillicons.dev/icons?i=firebase,cloudinary,git,github,docker,postman,figma,vercel" alt="Firebase, Cloudinary, Git, GitHub, Docker, Postman, Figma and Vercel" /><br />
      <sub>Firebase · Cloudinary · Git · GitHub · Docker · Postman · Figma · Vercel</sub>
    </td>
  </tr>
</table>

**My through-line:** TypeScript for safer application code, explicit API contracts between client and server, and data models shaped by the workflow—not by the UI alone.

## 02 / Inside a build

### Prescripto — a multi-role appointment platform

Rather than presenting a list of project names, here's a closer look at how one full-stack application is structured.

Prescripto separates the patient experience, administrative operations, and doctor workspace while connecting them to a shared API and data layer.

<p align="center">
  <img src="https://raw.githubusercontent.com/riponmondalbd/riponmondalbd/design/premium-profile-readme/assets/prescripto-system-map.svg" width="100%" alt="Prescripto architecture: patient app, admin dashboard and doctor dashboard connect to an Express API, MongoDB and Cloudinary." />
</p>

| Layer | Implementation |
|:--|:--|
| Patient application | Doctor discovery, speciality filtering, appointment booking, profile and booking management |
| Admin workspace | Doctor management, appointment oversight and dashboard data |
| Doctor workspace | Appointment review, availability and profile management |
| API & data | Express 5, MongoDB, Mongoose and role-specific route groups |
| Supporting services | JWT authentication, Cloudinary media storage and Multer uploads |

**What this demonstrates:** multiple role-specific interfaces, a shared backend, separated API responsibilities, and an integrated media workflow.

[Explore the Prescripto repository →](https://github.com/riponmondalbd/Prescripto)

## 03 / How I approach engineering

**Start with the behaviour. Then choose the smallest reliable design that supports it.**

```mermaid
flowchart TD
    U(["USER NEED / BUSINESS RULE"])
    F["Map the flow<br/>Who can do what?"]
    C["Define the contract<br/>API · data · permissions"]
    B["Build one vertical slice<br/>UI → API → database"]
    V{"Does it behave<br/>correctly?"}
    S(["SHIP A VERIFIED CHANGE"])
    R["Trace the failure<br/>Input · access · state · network"]

    U --> F --> C --> B --> V
    V -- "Yes" --> S
    V -- "No" --> R --> C

    classDef start fill:#172554,stroke:#60a5fa,color:#eff6ff,stroke-width:2px
    classDef work fill:#111827,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef decision fill:#422006,stroke:#f59e0b,color:#fffbeb,stroke-width:1.5px
    classDef done fill:#14532d,stroke:#84cc16,color:#f0fdf4,stroke-width:2px
    class U start
    class F,C,B,R work
    class V decision
    class S done
```

I use four practical checks while building:

| Check | Question I ask | Engineering response |
|---|---|---|
| **Ownership** | Who is allowed to perform this action? | Enforce authorization at the API—not only by hiding a button. |
| **Integrity** | What must remain true after this operation? | Validate inputs and protect important state changes at the data boundary. |
| **Resilience** | What happens when a request fails or data is missing? | Design loading, empty, validation, and error states as part of the feature. |
| **Maintainability** | Can the next change be made without untangling everything? | Keep responsibilities clear and deliver in small, reviewable slices. |

## 04 / Current focus

- Building maintainable full-stack applications with **TypeScript, React / Next.js, Node.js, and PostgreSQL**.
- Strengthening **authentication, authorization, API validation, and database design**.
- Improving delivery habits through **small changes, Git-based reviews, testing, and CI-friendly workflows**.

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
