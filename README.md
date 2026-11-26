<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-dark.svg" width="100%" alt="Muhammed Emre Eğer — Java Backend Developer, Full-Stack Ready. Builds secure, maintainable REST APIs with Spring Boot, Spring Security and PostgreSQL. Shipped Supplog, now building a reusable e-commerce backend template. Open to junior Java backend roles." />
</picture>

### Hi, I'm a Java backend developer.

Computer Engineering graduate. I build the **server side of web apps**: APIs, login and security, business rules and databases. I also build the **React interface**, so I can deliver a feature end to end.

**Contact me:**
<a href="https://www.linkedin.com/in/m-emre-eger/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
<a href="mailto:m.emre.eger@gmail.com"><img src="https://img.shields.io/badge/Email_me-0284C7?style=for-the-badge&logo=gmail&logoColor=white" alt="Send me an email" /></a>
<a href="https://medium.com/@m.emre.eger"><img src="https://img.shields.io/badge/Medium_articles-111827?style=for-the-badge&logo=medium&logoColor=white" alt="My articles on Medium" /></a>

| | |
| --- | --- |
| **Looking for** | Junior Java Backend or backend-focused Full-Stack role |
| **Main skills** | Java 21 · Spring Boot · Spring Security · PostgreSQL · REST APIs |
| **Best example of my work** | [Supplog](#featured-project-supplog), a completed, live app I built end to end |
| **Currently building** | A reusable e-commerce backend template that can be adapted to any store. Private repository; happy to walk through it in an interview. |

## Featured project: Supplog

A health-routine app I built **on my own, from the database to the interface**. It is **completed** and live online.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/supplog-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/supplog-light.svg" />
  <img src="assets/supplog-dark.svg" width="100%" alt="Supplog overview. How it works: 1. add a medicine or vitamin with its dosage, 2. set a routine with a time and frequency, 3. check each dose off as taken, skipped or missed. Also includes secure sign-in, family supporters, an admin panel and e-mail password reset. Built with Java 21, Spring Boot, Spring Security, PostgreSQL, React, TypeScript and Docker." />
</picture>

| Link | What you will find |
| --- | --- |
| [**Try the live app ↗**](https://supplog.vercel.app/) | The working application |
| [**Backend code ↗**](https://github.com/memreeger/supplog) | Java / Spring Boot API: **my main work, best place to review my code** |

**Behind the scenes**
- **Secure login:** short-lived JWTs that renew automatically; reusing a stolen token closes the whole session.
- **Access control:** users reach only their own data; admins have a separate panel with an audit log (RBAC).
- **Missed-dose detection:** a background job marks a dose as missed after a 30-minute to 2-hour grace period.
- **Delivery:** PostgreSQL with Flyway migrations, Docker, deployed on Railway and Vercel.

<details>
<summary><b>For developers: architecture diagram</b> (click to open)</summary>
<br />

```mermaid
flowchart LR
  W["Web app<br/>React + TS on Vercel"] -->|"HTTPS /api"| F["Security filters<br/>rate limit + JWT check"]
  F --> C["Controllers"] --> S["Services<br/>business rules"] --> R["Repositories<br/>JPA"] --> DB[("PostgreSQL<br/>Flyway")]
  S -. "after save" .-> M["E-mail<br/>Brevo"]
  J["Scheduled job"] -. "marks missed doses" .-> DB
```

</details>

## Skills

| Area | Technologies | Used for |
| --- | --- | --- |
| **Backend** | Java 21 · Spring Boot · Spring Security · JWT · Spring Data JPA · Hibernate | REST APIs, login and permissions, business logic |
| **Database** | PostgreSQL · SQL · JDBC · Flyway | Data modelling, queries, schema versioning |
| **Frontend** | React · TypeScript · Tailwind CSS · React Hook Form · Zod · Firebase | Screens and forms that use my APIs |
| **Tools & practices** | Git · Maven · Docker · OOP · SOLID · Layered architecture | Clean, maintainable code and deployment |

## Other projects

<table>
  <tr>
    <td valign="top" width="50%">
      <b>Arcane Game</b>: a Java card game that saves your progress in PostgreSQL. Built without frameworks to practise core Java and OOP (enums, Factory pattern, JDBC).
      <br /><a href="https://github.com/memreeger/arcane-card-game-java"><b>View the code ↗</b></a>
    </td>
    <td valign="top" width="50%">
      <b>NORA Shop</b>: an online shop interface for guests and signed-in users, with Firebase sign-in, a cart that survives sign-in, filters and multiple languages.
      <br /><a href="https://github.com/memreeger/eCommercial"><b>View the code ↗</b></a>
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
