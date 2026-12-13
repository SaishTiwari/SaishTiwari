<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=17313B&center=true&vCenter=true&width=640&lines=Hi%2C+I'm+Saish+Tiwari+%F0%9F%91%8B;Backend+%26+Cloud+Engineer;I+build+software+that+heals+itself;Java+%C2%B7+Spring+Boot+%C2%B7+AWS+%C2%B7+Kubernetes" alt="Typing intro" />

**Software Engineer · B.S. Software Engineering, First Class Honors (Dec 2026)**
**AWS Certified Solutions Architect – Associate**

Building dependable backend systems, resilient applications, and infrastructure that makes engineering simpler.

[![Portfolio](https://img.shields.io/badge/Portfolio-saishtiwari.vercel.app-17313B?style=for-the-badge&logo=vercel&logoColor=white)](https://saishtiwari.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saishtiwari-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/saishtiwari)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tiwarisaish381@gmail.com)

📍 Chantilly, VA · **Open to relocation and engineering opportunities across the United States**

</div>

---

## 🔥 Flagship project: Phoenix Framework

<div align="center">

[![Maven Central](https://img.shields.io/maven-central/v/io.github.saishtiwari/phoenix-core?style=flat-square&color=17313B&label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.saishtiwari/phoenix-core)
[![License](https://img.shields.io/badge/License-Apache_2.0-8A9A8B?style=flat-square)](https://github.com/SaishTiwari/phoenix-framework/blob/main/LICENSE)
![Java](https://img.shields.io/badge/Java-21-A47B50?style=flat-square)
[![CI](https://github.com/SaishTiwari/phoenix-framework/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/SaishTiwari/phoenix-framework/actions/workflows/ci.yml)

### *What if applications could recover from failures on their own?*

</div>

Phoenix is an open-source, policy-driven Java framework for automated fault detection, classification, and recovery in distributed applications. It is published on Maven Central, so Java teams can add it with Maven or Gradle.

<table>
<tr>
<td width="50%" align="center">

```text
┌──────────────────────┐
│   Service Registry   │
└──────────┬───────────┘
           │
┌──────────▼───────────┐
│  Monitoring Engine   │
└──────────┬───────────┘
           │
┌──────────▼───────────┐
│Failure Classification│
└──────────┬───────────┘
           │
┌──────────▼───────────┐
│   Recovery Engine    │
└──────────────────────┘
```

<sub>DETECT → CLASSIFY → RECOVER</sub>

</td>
<td width="50%" valign="top">

**Built for resilience**

- 💓 Heartbeat and HTTP health-check monitoring
- 🧭 Dynamic service discovery
- 🧪 Automated fault classification
- 🛠️ Policy-driven recovery: restart, isolate, or reroute
- ⚡ Per-service circuit breakers
- 🔁 Bounded retries with exponential backoff
- 🕒 Central event timeline for diagnosis
- 💥 Controlled failure injection

</td>
</tr>
</table>

<div align="center">

| 🧪 **1,057** | ✅ **3 / 3** | 📦 **1.0.1** |
|:---:|:---:|:---:|
| passing JUnit tests<br/>(916 core, 141 demo) | checkout orders succeeded<br/>through a simulated outage | published on<br/>Maven Central |

</div>

<details>
<summary><b>📥 Install Phoenix (click to expand)</b></summary>

<br/>

```xml
<dependency>
    <groupId>io.github.saishtiwari</groupId>
    <artifactId>phoenix-core</artifactId>
    <version>1.0.1</version>
</dependency>
```

</details>

<details>
<summary><b>🤝 Want to contribute? (click to expand)</b></summary>

<br/>

Interested in distributed systems, fault tolerance, or open-source Java? Architectural ideas, bug reports, documentation improvements, research collaborations, and code contributions are welcome. You don't need to be an expert to contribute.

[Explore Phoenix](https://github.com/SaishTiwari/phoenix-framework) · [Contribute](https://github.com/SaishTiwari/phoenix-framework/blob/main/CONTRIBUTING.md) · [Open an issue](https://github.com/SaishTiwari/phoenix-framework/issues) · [Maven Central](https://central.sonatype.com/artifact/io.github.saishtiwari/phoenix-core)

<sub>Currently intended for development, research, and experimentation.</sub>

</details>

---

## 📈 Results from my work

<div align="center">

| 🚀 **61%** | 🏗️ **73%** | 💰 **30%** | 🚨 **80%** |
|:---:|:---:|:---:|:---:|
| faster staging deployments<br/>**18 → 7 min** | faster environment setup<br/>**45 → 12 min** | projected compute savings<br/>**$40 → $28** | faster failure detection<br/>**10 → 2 min** |

<sub>Results from development and test environments at Yaksha Soft.</sub>

</div>

<details>
<summary><b>💼 Yaksha Soft · Backend & Cloud Engineer · Jul 2025 – Feb 2026</b></summary>

<br/>

- Developed **10+ Spring Boot REST endpoints** for account management, access control, and business workflows, with JPA and Hibernate on PostgreSQL and MySQL.
- Optimized API performance, cutting average response time by **~20%** by tuning SQL queries, indexes, connection pools, and caching.
- Reduced invalid and failed requests by **~25%** with input validation, centralized exception handling, and standardized HTTP errors.
- Cut staging deployment time by **61%** (18 → 7 min, average of five runs) with GitHub Actions, Docker, dependency caching, and parallel tests.
- Reduced rollout downtime from **45 seconds to under 5 seconds** using Kubernetes rolling updates and readiness probes.
- Cut time to detect simulated failures by **80%** (10 → 2 min) with CloudWatch error-rate alarms and Amazon SNS.
- Cut AWS test environment setup by **73%** (45 → 12 min) by provisioning EC2, VPC subnets, security groups, and IAM roles with Terraform.
- Lowered projected monthly AWS compute cost by **30%** ($40 → $28) by right-sizing and scheduling an EC2 test instance.

</details>

<details>
<summary><b>☁️ Adex International · Cloud Engineering Apprentice · Apr 2025 – Jun 2025</b></summary>

<br/>

- Secured workloads across EC2, S3, RDS, and Lambda with IAM roles, VPC subnets, and security groups for least-privilege access.
- Built CloudWatch dashboards and alarms to reduce manual monitoring effort, and applied S3 lifecycle policies to cut unnecessary storage.

</details>

---

## 🧰 Tech toolkit

<table>
<tr>
<td width="50%" valign="top">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven" height="36" />

**Backend engineering**
Java, Spring Boot, REST APIs, Microservices, Spring Security, JWT, OAuth 2.0, JPA/Hibernate

</td>
<td width="50%" valign="top">

<img src="https://skillicons.dev/icons?i=aws,terraform,linux,bash" height="36" />

**Cloud infrastructure**
AWS (EC2, S3, RDS, Lambda, IAM, VPC, CloudWatch, SNS), Terraform, Infrastructure as Code

</td>
</tr>
<tr>
<td valign="top">

<img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,git" height="36" />

**Delivery & automation**
Docker, Kubernetes, CI/CD, GitHub Actions, Maven, Git

</td>
<td valign="top">

<img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,py" height="36" />

**Data & reliability**
PostgreSQL, MySQL, MongoDB, Python, SQL optimization, JUnit, Fault Tolerance

</td>
</tr>
</table>

---

## 🛠️ Selected work

<table>
<tr>
<td width="32%" align="center">

```text
API Gateway
     │
Domain Services
     │
 PostgreSQL
```

</td>
<td width="68%">

<sub>MICROSERVICES / BACKEND</sub>

### CloudDine

Containerized microservices for orders, menus, and users with centralized authentication and API Gateway communication.

`Java` `Spring Boot` `Docker` `Kubernetes`

</td>
</tr>
<tr>
<td align="center">

```text
Booking Request
      │
Optimistic Lock
      │
  Reservation
```

</td>
<td>

<sub>BACKEND / CONCURRENCY</sub>

### Movie Ticketing API

Transactional booking workflows with optimistic locking to prevent conflicting seat reservations and keep data consistent.

`Java` `Spring Boot` `PostgreSQL`

</td>
</tr>
<tr>
<td align="center">

```text
  Customer
      │
  WebSocket
      │
    Driver
```

</td>
<td>

<sub>LOGISTICS / REAL-TIME SYSTEMS</sub>

### Bojh

A logistics and vehicle booking platform with real-time messaging, live location tracking, and authenticated booking workflows.

`Node.js` `MongoDB` `Firebase` `WebSockets`

</td>
</tr>
</table>

[Explore all repositories →](https://github.com/SaishTiwari?tab=repositories)

---

## 🎓 Background & leadership

<details>
<summary><b>🎓 Education and certifications</b></summary>

<br/>

- **University of Bedfordshire**: B.S. Software Engineering, First Class Honors, Dec 2026
- **AWS Certified Solutions Architect – Associate**
- Cisco CCNA v7: Introduction to Networks
- JPMorgan Chase Software Engineering Job Simulation (Forage)

</details>

<details>
<summary><b>🏆 Leadership and achievements</b></summary>

<br/>

- 🥇 Winner, **Code for Good Hackathon** (sustainability goals)
- 🤖 President, **Computer and Robotics Club** (50+ members): led hackathons and events, and introduced a new AI-assisted format to college coding events

</details>

---

## 📊 GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=SaishTiwari&show_icons=true&hide_border=true&bg_color=00000000&title_color=17313B&icon_color=A47B50&text_color=555" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SaishTiwari&layout=compact&hide_border=true&bg_color=00000000&title_color=17313B&text_color=555" alt="Top languages" />

</div>

---

## 🌱 Currently exploring

`GitOps` `Argo CD` `Flux` `Distributed Systems` `Fault Tolerance` `Infrastructure Automation`

---

<div align="center">

### Let's build something resilient together.

[![Portfolio](https://img.shields.io/badge/Portfolio-View-17313B?style=for-the-badge)](https://saishtiwari.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/saishtiwari)
[![Email](https://img.shields.io/badge/Email-Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tiwarisaish381@gmail.com)

<sub>Building. Breaking. Learning. Rebuilding.</sub>

</div>
