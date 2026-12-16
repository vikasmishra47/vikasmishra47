<div align="center">

<!-- Animated Waving Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:2563eb&height=190&section=header&text=Hi%2C%20I'm%20Vikas%20Mishra&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Java%20Backend%20Developer%20%7C%20Spring%20Boot%20%E2%80%A2%20Microservices%20%E2%80%A2%20REST%20APIs&descSize=16&descAlignY=62" width="100%" alt="Vikas Mishra Header Banner"/>

<!-- Animated Typing Intro -->
<a href="https://github.com/vikasmishra47">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=Java+Backend+Developer+(1+YOE);Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+REST+APIs;Spring+Security+(JWT+%26+RBAC)+%E2%80%A2+PostgreSQL;Open-Source+Contributor+%7C+Clean+Architecture" alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vikas%20Mishra-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vikas-mishra-3613a62a3/)
[![Email](https://img.shields.io/badge/Email-viksamishra1504%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:viksamishra1504@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-vikasmishra47-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vikasmishra47)

</div>

---

### About Me

I'm a **Java Backend Developer** with **1 year of hands-on experience** building secure, scalable backend services in **Java** and **Spring Boot** for enterprise applications. I hold an **MCA from Bennett University** (CGPA: 8.5/10) and enjoy designing clean layered architectures, optimizing SQL/JPA data layers, and securing APIs with JWT & role-based access control.

- **Current Role:** Java Developer @ **ArcGeodesy Pvt. Ltd.** *(GIS-based enterprise backend services)*
- **Core Focus:** Spring Boot REST APIs, Spring Data JPA / Hibernate, Spring Security (JWT & RBAC), PostgreSQL / MySQL, JUnit & Mockito
- **Exploring:** Event-driven microservices with Apache Kafka, Redis caching, Dockerized deployments, and CI/CD

---

### Tech Stack

#### Backend & Core
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate_JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Apache Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

#### Databases, Caching & Messaging
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)

#### Testing, DevOps & Frontend Familiarity
![JUnit5](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logo=java&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

### Featured Projects

| Project | Description | Tech Stack |
| :--- | :--- | :--- |
| [**Credit Score Analysis Tool**](https://github.com/vikasmishra47/credit-card-score-calculator) | Multi-service credit scoring platform with API Gateway, JWT authentication, Redis caching, Kafka event notifications, Swagger/OpenAPI docs, JUnit/Mockito CI tests, and React dashboard. | `Java 17` `Spring Boot 3.3` `Spring Cloud Gateway` `MySQL` `Redis` `Kafka` `React` `Docker` |
| [**LegalHelp — Advocate Management System**](https://github.com/vikasmishra47/Advocate-Management-System) | Full-stack legal practice & case management system featuring role-based JWT auth, case/client CRUD, hearing calendar, property registry & stamp duty calculator, and 15 Jest/Supertest suites. | `Node.js` `Express` `MongoDB` `React 18` `JWT` `Jest` `Supertest` |
| [**Contact Management System**](https://github.com/vikasmishra47/Contact-Management-System) | Clean Core Java OOP console application supporting contact creation, duplicate prevention, multi-field search (name/phone), and deletion. | `Core Java` `OOP` `Collections` |
| [**Diabetes Prediction App**](https://github.com/vikasmishra47/diabetes-prediction) | Interactive ML web app predicting diabetes risk from 8 clinical features using a trained scikit-learn classifier. | `Python` `Streamlit` `scikit-learn` `NumPy` |

---

### How I Build Backend Systems

```mermaid
flowchart LR
    C["Client / UI"] --> GW["API Gateway & CORS"]
    GW --> SEC["Spring Security + JWT Filter"]
    SEC --> CTRL["REST Controllers (@Valid DTOs)"]
    CTRL --> SVC["Service Layer (Business Logic)"]
    SVC --> CACHE[("Redis Cache")]
    SVC --> DB[("PostgreSQL / MySQL")]
    SVC --> MQ[["Kafka Events"]]
```

- **Clean Separation of Concerns:** Controller → Service → Repository with dedicated DTOs and centralized exception handling.
- **Security First:** BCrypt password hashing, stateless JWT verification, and role-based access control.
- **Testability:** Unit & integration tests using JUnit 5 and Mockito for core business logic.

---

### Contribution Snake & GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vikasmishra47/vikasmishra47/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vikasmishra47/vikasmishra47/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/vikasmishra47/vikasmishra47/output/github-contribution-grid-snake.svg" />
</picture>

<br/><br/>

<img height="170em" src="https://github-readme-stats.vercel.app/api?username=vikasmishra47&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="Vikas Mishra GitHub Stats"/>
<img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vikasmishra47&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>

<br/>

[![GitHub Streak](https://streak-stats.demolab.com?user=vikasmishra47&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=vikasmishra47&theme=tokyo-night&hide_border=true&area=true" width="95%" alt="Contribution Activity Graph"/>

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:2563eb&height=110&section=footer" width="100%" alt="Footer Wave"/>

</div>
