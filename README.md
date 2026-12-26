<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/qasimmirza2110/qasimmirza2110/main/assets/mumbai-mobile.webp">
  <img src="./assets/mumbai-wide.webp" width="100%" alt="Qasim Hussain Mirza — Software Development Engineer in Mumbai, India">
</picture>
</p>

<p align="center">
  <a href="https://qasimmirza-dev.netlify.app/"><strong>Portfolio</strong></a> ·
  <a href="https://github.com/qasimmirza2110/qasimmirza2110/blob/main/assets/Qasim-Hussain-Mirza-Resume.pdf"><strong>Résumé</strong></a> ·
  <a href="https://www.linkedin.com/in/qasimmirza2110/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:qasimmirza2110@gmail.com"><strong>Email</strong></a>
</p>

I’m Qasim, a **Java backend developer** based in Mumbai. Since September 2026, I’ve been a **Junior Software Developer Intern at Actify**, building reporting APIs with Spring Boot and PostgreSQL. I write queries that combine date ranges and multi-select filters, and enforce access rules that keep each company’s records private.

I’m open to **full-time backend engineering roles** and select freelance projects.

## Selected projects

### <img src="./assets/invoice.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; Invoice Process

I built an API that extracts data from batches of up to **100 invoice PDFs**. A PostgreSQL queue keeps requests within Gemini’s rate limits. If a reviewer changes a total while an administrator has the old version open, the API returns `409` to block approval of the old version and keeps both versions for comparison.

[Source code](https://github.com/qasimmirza2110/Invoice-Process) · [Approval tests](https://github.com/qasimmirza2110/Invoice-Process/blob/1ff14066da7db09e987e14f9e57a34728a3f98e7/src/test/java/com/actify/invoice/pgtest/ReviewApprovalPgIntegrationTest.java#L55-L118) · [OpenAPI](https://github.com/qasimmirza2110/Invoice-Process/blob/main/docs/openapi.yaml)

### <img src="./assets/rolesync.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; RoleSync

I built this recruitment platform with Spring Boot, MySQL and React. If a company edits details that require verification, the backend takes its jobs offline and sends the company back for review in one transaction. The **299 backend tests** cover cases such as duplicate applications and attempts to skip hiring stages.

[Architecture](https://github.com/qasimmirza2110/RoleSync-Portfolio#architecture) · [Screenshots](https://github.com/qasimmirza2110/RoleSync-Portfolio#screenshots) · [Tests](https://github.com/qasimmirza2110/RoleSync-Portfolio#testing--qa)

### <img src="./assets/ledger.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; Double-Entry Ledger

In this internship project, reversing a ₹1,000 transfer also refunds the ₹15 fee and ₹2.70 in tax. My integration tests verify that the four original entries stay intact and the same transfer can’t be reversed twice.

[Source code](https://github.com/qasimmirza2110/Actify-Task-1-Financial-Ledger) · [Reversals](https://github.com/qasimmirza2110/Actify-Task-1-Financial-Ledger/blob/79ecc2557383450201fd7520e0ede8754d18dca5/src/test/java/com/actify/financialledger/transaction/FinancialTransactionIT.java#L312-L361) · [Interest](https://github.com/qasimmirza2110/Actify-Task-1-Financial-Ledger/blob/79ecc2557383450201fd7520e0ede8754d18dca5/src/test/java/com/actify/financialledger/interest/InterestIT.java#L50-L79)

## Client work

**[110 Suppliers](https://qasimmirza-dev.netlify.app/work/110-suppliers)** · I replaced a wholesaler’s spreadsheet with an offline Android app. The owner wanted to keep selling when stock on the shelf didn’t match the records. The app lets the sale go through and flags the discrepancy for review.

**[Cakes by Fariha](https://cakesbyfariha.netlify.app/)** · I built a Next.js site for a home baker in Lucknow. Customers can browse 45 designs by occasion and request a custom quote on WhatsApp.

## Background

I’m pursuing an **MCA at Manipal University Jaipur** (online, expected 2028). I earned my BCA from Tilak Maharashtra Vidyapeeth in 2025.

<details>
<summary><strong>Technical skills and more code</strong></summary>

- **Backend** · Java 8 and 17, Spring Boot, Spring Security, Spring Data JPA, Hibernate
- **Data** · PostgreSQL, MySQL, SQL, JSONB, Flyway
- **Testing** · JUnit 5, Mockito, MockMvc, Postman, GitHub Actions
- **Web and mobile** · React, TypeScript, Next.js, Kotlin, Jetpack Compose, Room

[Employee search and pagination](https://github.com/qasimmirza2110/Actify-Task-2-Employee-Pagination) · [Role-based user management](https://github.com/qasimmirza2110/user-management-system) · [Live football scores](https://github.com/qasimmirza2110/TikiTaka-Score-Tracker)

</details>

[qasimmirza2110@gmail.com](mailto:qasimmirza2110@gmail.com)
