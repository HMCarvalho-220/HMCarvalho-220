<h1 align="center">Hey, I'm Hugo Macedo de Carvalho 👋</h1>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&duration=2300&pause=1600&color=168C91&center=true&vCenter=true&width=480&height=42&lines=SELECT+title+FROM+backlog...;42+games+found.;Still+playing+the+same+one." alt="42 games in my backlog. Still playing the same one." />
</p>
<p align="center"><strong>Software Engineering at PUC Minas</strong> · Belo Horizonte, Brazil · Expected June 2028<br>
<a href="https://www.linkedin.com/in/hugo-macedo-carvalho/">LinkedIn</a> · <a href="mailto:hm.carvalho2002@gmail.com">Email</a></p>

<p align="center">
<img alt="Java" src="https://img.shields.io/badge/Java-B54324?style=flat-square&logo=openjdk&logoColor=white" /> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-33762D?style=flat-square&logo=springboot&logoColor=white" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-235FAD?style=flat-square&logo=typescript&logoColor=white" /> <img alt="React" src="https://img.shields.io/badge/React-15566F?style=flat-square&logo=react&logoColor=white" /> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-B31D46?style=flat-square&logo=nestjs&logoColor=white" /> <img alt="Python" src="https://img.shields.io/badge/Python-315C85?style=flat-square&logo=python&logoColor=white" /> <img alt="SQL" src="https://img.shields.io/badge/SQL-574698?style=flat-square&logo=postgresql&logoColor=white" />
</p>

I build backend services and automate repetitive tasks. Right now I'm studying **data engineering with Python and SQL**. I'm open to internships and junior roles in software, data, and automation, including remote work from Brazil.

## 🎮 Alexandria · Where did I buy that game?

My teammate and I built a desktop app to bring scattered game libraries together for our capstone at PUC Minas. I integrated **Steam, Epic Games, and IGDB**. We worked together on the React and Electron interface, the NestJS backend, and the PostgreSQL database.

### 🕹️ Your turn · One game, two stores

Imagine you own the same game on Steam and Epic. Both copies share an IGDB ID. How many games does this query count?

```sql
WITH library (store, igdb_id) AS (
  VALUES ('Steam', 42), ('Epic', 42), ('Steam', 99)
)
SELECT COUNT(DISTINCT igdb_id) FROM library;
```

<details>
<summary><b>▶ Reveal the answer</b></summary>

**Two games, three copies.** The two copies of game 42 count as one game because the query counts unique IDs. Change the expression to `COUNT(*)` and you get three rows instead.

</details>

## 🛠️ More projects

| Project | What I built |
| --- | --- |
| 📚 [WeBook](https://github.com/arthurcuri/webook-tis2) | Added availability and return checks, plus two REST endpoints for late returns and on-time rates. **Java · Spring Boot · MySQL** |
| 🍽️ [CozinhaConecta](https://github.com/Gabriel-Tabatinga/Cozinha-conecta) | Built the table checkout screen and blocked checkout unless a completed order was still unpaid. Contributed to the REST API. **React · Next.js · TypeScript · Spring Boot · MongoDB** |

## 💼 Experience

**Technology Intern · City of Belo Horizonte**  
June 2026 – Present

I review documents and track records in Google Sheets. I used Google Apps Script to automate email reminders for deadlines and built dashboards in Looker Studio.

**Intern · TopDown Sistemas**  
October 2021 – October 2023 · Remote

I ran automated Java tests with JUnit and Mockito, used existing CI/CD pipelines in Azure DevOps, and queried SQL Server and Oracle to validate data. I also wrote an onboarding guide and helped new interns get started.
