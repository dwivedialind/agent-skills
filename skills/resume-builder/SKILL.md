---
name: resume-builder
description: Build, audit, and refine high-impact, ATS-friendly, and interview-defensible resumes. Use when the user asks to create, review, rewrite, proofread, or tailor a resume or CV, optimize it for the job market, condense it to one page, or prepare an interview defense checklist based on their resume.
---
# Resume Builder

A structured workflow for turning raw career history, project notes, and architecture docs into a concise, ATS-friendly, and 100% interview-defensible resume.

## When to Use

- The user wants to create a new resume or rewrite an existing draft.
- The user shares project notes, PR histories, or architecture documents to extract resume bullets.
- The user asks to tailor a resume for the current job market or a specific job description (JD).
- The user asks for a line-by-line proofread, ATS keyword audit, or interview readiness checklist for their resume.

## Steps

### 1. Gather Context and Target Positioning

- Ask for or review the user's current resume, target roles, years of experience, and any supporting project notes or architecture docs.
- Identify positioning goals: determine whether the user wants a broad, stack-agnostic profile (to maximize interview volume) or a niche specialist profile.
- Default to a **strict one-page format** for candidates with under 7 years of experience unless they explicitly request two pages.

### 2. Audit for Factual Grounding and Defensibility

Every claim on a resume is fair game in a technical screen. Before rewriting, enforce strict honesty:

- **No invented metrics:** Never fabricate percentages, latency numbers, or reliability claims (such as "0% failures"). If a metric is unmeasured, describe the concrete engineering mechanism instead.
- **Accurate scope attribution:** Distinguish between solo ownership ("Built", "Implemented") and team-level business outcomes ("Contributed to a platform that...").
- **Evidence-backed skills:** Every skill listed in the Technical Skills section should be backed by an Experience bullet or explicitly confirmed by the user as interview-ready. Flag and remove "orphan" buzzwords.
- **No overclaiming architecture:** Do not add broad labels (such as "Distributed Systems" or "Event-Driven Architecture") unless the user's hands-on work can withstand deep-dive interview questions on those topics.

### 3. Structure and Rewrite for External Readers

- **Headline and Summary:** Keep the headline concise and aligned with target roles. Write a 2-sentence summary highlighting years of experience, core stack, and system strengths without repeating bullet content.
- **ATS-Safe Skills Formatting:** Group technical skills into clean, single-column lines with bolded category labels (such as Languages, Frontend, Backend, Data and Cloud). Never use visual skill bars, progress meters, star ratings, multi-column layout tables, or a single uncategorized comma-separated list.
- **Company and Project Context:** If a company or internal product is not universally known, add a single short, neutral context line (no marketing fluff) explaining what the company or product does.
- **High-Signal Bullets:** Keep each bullet focused on 1 to 2 related ideas. Split overloaded bullets. Vary opening action verbs so consecutive bullets do not repeat the same opener.
- **Transparent Background:** Keep education honest (do not hide non-CS degrees when paired with strong software experience or bootcamps/diplomas, as hiding a branch can look evasive). Keep certifications to a single compact line if they reinforce the target role.

### 4. Line-by-Line Proofread and Sanity Check

Before finalizing or exporting:

- Check for typos, repeated adjectives (e.g., using "scalable" twice in one sentence), and leftover terms from earlier edits (e.g., removing a concept from the headline but leaving it in Skills).
- Verify that contact details (location, phone, email, LinkedIn, GitHub) are intact and formatted cleanly on one line.
- Confirm the final layout fits cleanly on the target page count with no spillover onto a second page.

### 5. Deliver Interview Defense Checklist and Export

- When requested, generate a **Tech and Story Checklist** mapping every listed skill and project bullet to the exact concepts and debugging/design stories the candidate should be ready to defend.
- Export to PDF or DOCX when the user is ready, and advise keeping a Master Resume for minor tactical keyword swaps per JD.

## Gotchas

- **Automated linter noise:** Standard prose proofreaders often flag resume headings for using "&" or missing trailing periods on skill lists and headers. Ignore those false positives; fix only genuine typos, repeated verbs, and grammar errors.
- **Over-rigid skill buckets:** Basic 3-tier splits (Languages, Frameworks, Tools) work for students, but mid-level and senior engineers spanning multiple domains should use domain-specific rows (e.g., Frontend, Backend, Data, AI) so hiring managers can scan core strengths in seconds.
- **Stack lock-in:** Putting a single niche framework in the main headline can filter the candidate out of broader roles. Use a balanced headline unless the user specifically wants to target that framework.
- **QA vs. Engineering framing:** If the user built APIs or features and also caught data bugs, lead with the engineering work and frame the bug-catching as cross-service data integrity or debugging rather than pure QA.
