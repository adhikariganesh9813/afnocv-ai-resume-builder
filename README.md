# AFNOCV — AI Resume Builder

**Live demo:** [mediumblue-caterpillar-247731.hostingersite.com](https://mediumblue-caterpillar-247731.hostingersite.com/)

A full-stack web app that turns a candidate's saved profile and a target job description into a **tailored, ATS-friendly resume and cover letter** using an LLM, with export to **PDF and DOCX**.

I built it to learn core AI-engineering skills hands-on: structured-output prompting, prompt design for controlled rewriting, and guardrails that stop an LLM from inventing facts.

<p align="center">
  <img src="afnocv-screenshot.webp" alt="AFNOCV landing page: tailor your resume to every job" width="100%"/>
</p>

## Features

- **Profile once, reuse everywhere.** Users save education, experience, projects, skills, certifications and languages in a normalized MySQL schema (13 tables).
- **Job-description tailoring with 3 levels.**
  - `natural` keeps the original bullets.
  - `basic_match` rewrites them for moderate alignment.
  - `max_match` rewrites them for the strongest alignment.
  - Sampling temperature rises by level.
- **Guardrails against hallucination.** Job titles, companies, dates, education and certification names are never rewritten, and the model may only pick skills that already exist in the profile.
- **Structured LLM output.** The DeepSeek chat API runs in JSON mode, and every response is validated against the expected fields before rendering.
- **Cover letter generation** from the same profile and job description.
- **Export** to PDF (PDFKit) and Word (docx).
- **Accounts:** JWT authentication with bcrypt-hashed passwords; generation history saved per user.

## Architecture

```mermaid
flowchart TB
    U["User (browser)<br/>HTML · CSS · JS"] -->|REST / JSON| API
    subgraph API["Express 5 API · Node.js"]
        R["Routes: auth · profile · generation · health"] --> C["Controllers"] --> S["Services"]
        S --> P["Prompt builders<br/>resume · cover letter"]
    end
    S --> DB[("MySQL<br/>users · profiles · generations")]
    P --> LLM["DeepSeek LLM<br/>(JSON mode)"]
    S --> EXP["PDF (PDFKit) · DOCX export"]
```

## How a resume is generated

1. Load the user's saved profile from MySQL.
2. Build a prompt from the profile, the job description and the chosen tailoring level.
3. Call the LLM in JSON mode with a level-specific temperature.
4. Validate the response: required fields present, no invented titles or skills, untouched sections preserved.
5. Render the result to the ATS template, save it to history, and export to PDF or DOCX on request.

## Tech stack

Node.js · Express 5 · MySQL (mysql2) · DeepSeek API · JWT · bcrypt · PDFKit · docx · vanilla HTML/CSS/JS · deployed on Hostinger

## Run locally

```bash
npm install
# create .env with MySQL credentials, JWT secret and DEEPSEEK_API_KEY
npm start              # http://localhost:3000
```

## Roadmap

- Embedding-based resume ↔ job-description match score (cosine similarity implemented from scratch)

---
Built by [Ganesh Adhikari](https://www.linkedin.com/in/adganesh) · [Portfolio](https://adhikariganesh9813.github.io)
