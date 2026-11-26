<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-dark.svg" width="100%" alt="Muhammed Emre Eğer — Java Backend Developer, Full-Stack Ready. Builds secure, maintainable REST APIs with Spring Boot, Spring Security and PostgreSQL. Open to junior Java backend roles." />
</picture>

### Hi, I'm a Java backend developer.

I build the **server side of web applications**: the APIs, login and security, business rules and the database behind them. I can also build the **user interface with React**, so I can take a feature from the database all the way to the screen.

**Contact me:**
<a href="https://www.linkedin.com/in/m-emre-eger/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
<a href="mailto:m.emre.eger@gmail.com"><img src="https://img.shields.io/badge/Email_me-0284C7?style=for-the-badge&logo=gmail&logoColor=white" alt="Send me an email" /></a>
<a href="https://medium.com/@m.emre.eger"><img src="https://img.shields.io/badge/Medium_articles-111827?style=for-the-badge&logo=medium&logoColor=white" alt="My articles on Medium" /></a>

<br />

## At a glance

| | |
| --- | --- |
| **Looking for** | Junior Java Backend Developer or backend-focused Full-Stack role |
| **Main skills** | Java 21 · Spring Boot · Spring Security · PostgreSQL · REST APIs |
| **Also works with** | React · TypeScript · Tailwind CSS |
| **Education** | Computer Engineering graduate |
| **Best example of my work** | [Supplog](#featured-project-supplog), a live app I built end to end (details below) |

<br />

## Featured project: Supplog

A health-routine app I built **on my own, from the database to the user interface**. It is live online, and the overview below shows what it does in three steps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/supplog-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/supplog-light.svg" />
  <img src="assets/supplog-dark.svg" width="100%" alt="Supplog overview. How it works: 1. add a medicine or vitamin with its dosage, 2. set a routine with a time and frequency, 3. check each dose off as taken, skipped or missed. Also includes secure sign-in, family supporters, an admin panel and e-mail password reset. Built with Java 21, Spring Boot, Spring Security, PostgreSQL, React, TypeScript and Docker." />
</picture>

#### Where to look

| Link | What you will find there |
| --- | --- |
| [**Try the live app ↗**](https://supplog.vercel.app/) | The working application. You can create an account and try it yourself. |
| [**Backend code ↗**](https://github.com/memreeger/supplog) | Java and Spring Boot API. **This is my main work** and the best place to review my code. |
| [**Frontend code ↗**](https://github.com/memreeger/supplog-frontEnd) | The React and TypeScript interface that talks to the API. |

#### What I built

<table>
  <tr>
    <th align="left" width="50%">What users can do</th>
    <th align="left" width="50%">How it works behind the scenes</th>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li>Add medicines, vitamins and supplements with their dosage</li>
        <li>Create routines: what to take, at what time, and how often</li>
        <li>See today's list and mark each dose as <b>taken</b> or <b>skipped</b></li>
        <li>Browse their history by date</li>
        <li>Invite a family member as a <b>supporter</b> and choose which routines they can see</li>
        <li>Reset a forgotten password by e-mail</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li><b>Secure login</b>: short-lived tokens (JWT) that renew automatically. If a stolen token is reused, the whole session is closed.</li>
        <li><b>Access control</b>: users can only reach their own data; admins have a separate panel (RBAC).</li>
        <li><b>Missed-dose detection</b>: a background job marks a dose as <i>missed</i> after a grace period of 30 minutes to 2 hours.</li>
        <li><b>Admin audit log</b>: every change an admin makes is recorded with a reason.</li>
        <li><b>Reliable data</b>: PostgreSQL with versioned schema changes (Flyway), validation and clear error messages.</li>
        <li><b>Deployment</b>: Docker, API and database on Railway, interface on Vercel.</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>For developers: show the architecture diagram</b> (click to open)</summary>
<br />

How a request travels through the system, from the browser to the database:

```mermaid
flowchart LR
  W["Web app<br/>React + TS on Vercel"] -->|"HTTPS /api"| F["Security filters<br/>rate limit + JWT check"]
  F --> C["Controllers<br/>REST endpoints"] --> S["Services<br/>business rules"] --> R["Repositories<br/>JPA"] --> DB[("PostgreSQL<br/>Flyway migrations")]
  S -. "after save" .-> M["E-mail sender<br/>Brevo"]
  J["Scheduled job"] -. "marks missed doses" .-> DB
```

</details>

<br />

## Skills

| Area | Technologies | What I use them for |
| --- | --- | --- |
| **Backend** | <img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven" height="32" alt="" /><br />Java 21 · Spring Boot · Spring MVC · Spring Security · JWT · Spring Data JPA · Hibernate | Building REST APIs, login and permissions, business logic |
| **Database** | <img src="https://skillicons.dev/icons?i=postgres" height="32" alt="" /><br />PostgreSQL · SQL · JDBC · Flyway | Designing tables and relations, writing queries, versioning the schema |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,firebase" height="32" alt="" /><br />React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Hook Form · Zod · Firebase | Building the screens and forms that use my APIs |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,docker" height="32" alt="" /><br />Git · Maven · Docker · Railway · Vercel | Version control, builds and putting apps online |
| **Principles** | OOP · SOLID · Layered architecture · Design patterns · DTOs · Validation · Error handling · i18n | Keeping code clean, testable and easy to change |

<br />

## Other projects

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>Arcane Game</h3>
      <p><b>A card game that runs in Java and saves your progress in a database.</b> Built without frameworks to practise core Java and object-oriented design.</p>
      <ul>
        <li>Four-round game with rules, user accounts and difficulty levels</li>
        <li>Three decks of 40 cards, modelled with enums and the Factory pattern</li>
        <li>Game state saved to PostgreSQL with JDBC</li>
      </ul>
      <p><sub>Java · PostgreSQL · JDBC · SOLID · DAO / DTO · Design patterns</sub></p>
      <p><a href="https://github.com/memreeger/arcane-card-game-java"><b>View the code ↗</b></a></p>
    </td>
    <td valign="top" width="50%">
      <h3>NORA Shop</h3>
      <p><b>An online shop interface</b> that works for both guests and signed-in users.</p>
      <ul>
        <li>Sign-in with Firebase; each user's data is saved separately</li>
        <li>Cart and favourites are kept when a guest signs in</li>
        <li>Product filters, pagination, multiple languages and a validated checkout form</li>
      </ul>
      <p><sub>React · TypeScript · Firebase · Zod · React Hook Form · Tailwind CSS</sub></p>
      <p><a href="https://github.com/memreeger/eCommercial"><b>View the code ↗</b></a></p>
    </td>
  </tr>
</table>

<details>
<summary><b>GitHub activity stats</b> (click to open)</summary>
<br />
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=memreeger&show_icons=true&hide=prs,issues&hide_title=true&hide_rank=true&include_all_commits=true&hide_border=true&bg_color=0D1117&text_color=C9D1D9&icon_color=22C55E&title_color=22C55E" />
    <img width="70%" src="https://github-readme-stats.vercel.app/api?username=memreeger&show_icons=true&hide=prs,issues&hide_title=true&hide_rank=true&include_all_commits=true&hide_border=true&bg_color=FFFFFF&text_color=334155&icon_color=15803D&title_color=15803D" alt="GitHub stats for memreeger: stars, commits and contributions" />
  </picture>
</p>
</details>

---

<p align="center">
  <b>Hiring for a Junior Java Backend role? I'd be glad to talk.</b><br />
  <a href="https://www.linkedin.com/in/m-emre-eger/">Message me on LinkedIn</a> · <a href="mailto:m.emre.eger@gmail.com">Send an email</a>
</p>
