<a href="https://github.com/memreeger">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img src="assets/header-dark.svg" width="100%" alt="Muhammed Emre Eğer — Java Backend Developer · Full-Stack Ready. Secure, maintainable REST APIs with Spring Boot, Spring Security and PostgreSQL." />
  </picture>
</a>

<p align="center">
  <a href="https://www.linkedin.com/in/m-emre-eger/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:m.emre.eger@gmail.com"><img src="https://img.shields.io/badge/Email-0284C7?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://medium.com/@m.emre.eger"><img src="https://img.shields.io/badge/Medium-111827?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="https://supplog.vercel.app/"><img src="https://img.shields.io/badge/Supplog-Live_demo-16A34A?style=for-the-badge&logo=vercel&logoColor=white" alt="Supplog live demo" /></a>
</p>

Computer Engineering graduate focused on **Java backend development**. I design APIs where the business rules are explicit, data is owned and authorized properly, and failure cases are handled on purpose — not by accident. I also build the **React + TypeScript** side, so I think in complete product flows, from the database row to the screen.

<br />

## Now building

<a href="https://github.com/memreeger/supplog">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/supplog-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/supplog-light.svg" />
    <img src="assets/supplog-dark.svg" width="100%" alt="Supplog — routine tracking for medicines, vitamins and supplements. Spring Boot 4 backend with rotating refresh tokens, RBAC, supporter scopes and a PENDING → COMPLETED / SKIPPED / MISSED execution lifecycle." />
  </picture>
</a>

<p>
  <a href="https://supplog.vercel.app/"><img src="https://img.shields.io/badge/Live_demo-supplog.vercel.app-16A34A?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
  <a href="https://github.com/memreeger/supplog"><img src="https://img.shields.io/badge/Backend-Spring_Boot_API-1E293B?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Backend repository" /></a>
  <a href="https://github.com/memreeger/supplog-frontEnd"><img src="https://img.shields.io/badge/Frontend-React_+_TS-1E293B?style=flat-square&logo=react&logoColor=61DAFB" alt="Frontend repository" /></a>
</p>

A backend-first, full-stack health routine platform — deployed on **Railway** (API + PostgreSQL) and **Vercel** (web).

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>Security &amp; sessions</h4>
      <ul>
        <li>15-min JWT access tokens + <b>rotating refresh tokens</b>, stored only as SHA-256 hashes</li>
        <li><b>Reuse detection</b> revokes the whole session family</li>
        <li><code>HttpOnly</code> / <code>SameSite=Strict</code> cookie for web, body token for mobile, <code>Origin</code> checks</li>
        <li><code>tokenVersion</code> invalidates sessions on password change, logout-all and admin actions</li>
        <li>RBAC, resource ownership checks, per-IP rate limiting</li>
        <li>Password reset that never reveals whether an e-mail exists; mail sent after commit</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h4>Domain &amp; data</h4>
      <ul>
        <li>Routine executions: <code>PENDING</code> → <code>COMPLETED</code> · <code>SKIPPED</code> · <code>MISSED</code></li>
        <li>Per-routine grace periods and a DB-driven scheduler for missed doses</li>
        <li><b>Supporters</b> with <code>ALL_ROUTINES</code> or <code>SELECTED_ROUTINES</code> access</li>
        <li>Admin panel with dashboard and an <b>audit log</b> — every write needs a reason</li>
        <li>Guards against removing the last active admin</li>
        <li>Flyway migrations, soft delete, JPA auditing, DTO validation, i18n errors, Docker</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>How a request flows through Supplog</b></summary>
<br />

```mermaid
flowchart LR
  W["React + TS<br/>(Vercel)"] -->|"/api proxy"| F["Rate limit → JWT filter"]
  F --> C[Controllers] --> S[Services] --> R[Repositories] --> DB[("PostgreSQL<br/>Flyway")]
  S -. "after commit" .-> M["MailSender<br/>(Brevo)"]
  J["Scheduler"] -. "marks MISSED" .-> DB
```

</details>

<br />

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven,postgres,docker,git,react,ts,vite,tailwind,firebase&perline=12" alt="Java, Spring, Hibernate, Maven, PostgreSQL, Docker, Git, React, TypeScript, Vite, Tailwind CSS, Firebase" />
</p>

| | |
| --- | --- |
| **Backend** | Java 21 · Spring Boot · Spring MVC · Spring Security · JWT · Spring Data JPA · Hibernate · REST APIs · OpenAPI |
| **Database** | PostgreSQL · SQL · JDBC · Flyway · Relational data modelling |
| **Engineering** | OOP · SOLID · Layered architecture · Design patterns · DAO / DTO · Validation · Exception handling · i18n |
| **Frontend** | React · TypeScript · Vite · Tailwind CSS · shadcn/ui · Context API · React Hook Form · Zod · Firebase |
| **Delivery** | Git · Maven · Docker · Railway · Vercel |

<br />

## More projects

<table>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/memreeger/arcane-card-game-java">Arcane Game</a></h3>
      <p>Persistent Java card game engine — framework-free, built to sharpen Core Java, OOP modelling and relational persistence.</p>
      <ul>
        <li>Rule-driven four-round gameplay with authentication and difficulty levels</li>
        <li>Three 40-card decks modelled with enums, <code>EnumSet</code> and a Factory</li>
        <li>Game state persisted through JDBC prepared statements</li>
      </ul>
      <p><sub><code>Java</code> <code>PostgreSQL</code> <code>JDBC</code> <code>SOLID</code> <code>DAO/DTO</code> <code>Design Patterns</code></sub></p>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/memreeger/eCommercial">NORA Shop</a></h3>
      <p>Frontend-focused e-commerce app covering realistic guest and signed-in shopping flows.</p>
      <ul>
        <li>Firebase authentication and per-user persistence</li>
        <li>Cart and favourites synced from <code>localStorage</code> to Firebase on sign-in</li>
        <li>Filtering, pagination, multilingual UI and validated checkout</li>
      </ul>
      <p><sub><code>React</code> <code>TypeScript</code> <code>Firebase</code> <code>Zod</code> <code>React Hook Form</code> <code>Tailwind</code></sub></p>
    </td>
  </tr>
</table>

<details>
<summary><b>GitHub stats</b></summary>
<br />
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=memreeger&show_icons=true&hide=prs,issues&hide_title=true&hide_rank=true&include_all_commits=true&hide_border=true&bg_color=0D1117&text_color=C9D1D9&icon_color=22C55E&title_color=22C55E" />
    <img width="70%" src="https://github-readme-stats.vercel.app/api?username=memreeger&show_icons=true&hide=prs,issues&hide_title=true&hide_rank=true&include_all_commits=true&hide_border=true&bg_color=FFFFFF&text_color=334155&icon_color=15803D&title_color=15803D" alt="GitHub stats for memreeger" />
  </picture>
</p>
</details>

---

<p align="center">
  <b>Open to Junior Java Backend and backend-focused Full-Stack roles.</b><br />
  <sub>Currently going deeper on Spring Security, REST API design and PostgreSQL.</sub>
</p>
