<h1 align="center">Hi, I'm Deepak Pander 👋</h1>
<p align="center"><b>Backend & Cloud Engineer</b> · Jaipur, India</p>
<p align="center">
  I build multi-tenant SaaS backends that move <b>medical data</b> and <b>money</b> safely,<br/>
  for US healthcare (Medicare, HIPAA X12 EDI), insurance commissions, payments and capital markets.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/deepak-pander-852029229"><img src="https://img.shields.io/badge/LinkedIn-Deepak%20Pander-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:deepakpander2003@gmail.com"><img src="https://img.shields.io/badge/Email-deepakpander2003%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### 🧭 What I do

- **Backend systems:** Java and Kotlin microservices on Spring Boot and Quarkus, with event-driven designs and a transactional outbox.
- **Data:** PostgreSQL in depth, including query tuning, row-level security for tenant isolation, and Liquibase migrations.
- **Cloud and delivery:** AWS (EKS, RDS, KMS, Lambda), Kubernetes, Helm, Terraform, CI/CD, release trains across many repositories.
- **Domain:** HIPAA X12 EDI (834, 837, 270/271, 276/277), Medicare commission reconciliation, NACHA ACH payouts, PII/PHI protection.

### 🏆 A few things I've shipped

- ⚡ Took a commission report that **never finished (200+ s timeout) down to 2.4 s** over 28k rows by tracing a missing index back to a migration.
- 🔐 Built **exact-match search over encrypted email addresses** with keyed-hash tokens, so PII stays encrypted at rest.
- 🏦 Hardened **NACHA ACH file generation** for agent payouts: spec-level field rules, validation, and tests for every file shape.
- 🩺 Built **X12 EDI pipelines** for claims, enrollment, eligibility and claim status on a health-insurance TPA platform.
- 🚀 Refreshed QA and dev from **anonymised production data, re-encrypted with each environment's own AWS KMS keys**, and caught a $59.6k misattribution before it shipped.

### 🛠️ Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat&logo=quarkus&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)

### 🔨 Currently building in public

<!-- Keep only what you are actually building; link each one once its repo exists. -->
- **x12-edi-toolkit**: parse and validate HIPAA 834, 837 and 276/277 files into clean JSON.
- **nacha-ach-kit**: generate and validate NACHA ACH files, with tests for every record type.

### 💬 Ask me about

PostgreSQL performance and row-level security · multi-tenant SaaS design · healthcare EDI · "why is it slow only in prod?"

---
<p align="center"><i>Most of my professional work lives in private company repositories. The projects here are my own.</i></p>
