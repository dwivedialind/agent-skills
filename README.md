# resume-builder

An Agent Skill that turns raw career history, project notes and architecture
docs into a concise, ATS-friendly resume where every claim holds up in an
interview.

## Install

```bash
npx skills add dwivedialind/resume-builder-skill
```

## Structure

```
skills/
└── resume-builder/
    └── SKILL.md
```

## What it does

- Rewrites or builds a resume (one page by default for under 7 years of experience)
- Audits every claim for factual grounding: no invented metrics, accurate
  scope attribution, no orphan skills or overclaimed architecture
- Tailors the resume to a target role or job description
- Runs a line-by-line proofread and ATS keyword check
- Generates an interview defense checklist mapping each skill and bullet to
  the concepts and stories you should be ready to discuss
- Advises on exporting to PDF or DOCX and keeping a master resume

## When it triggers

Ask things like:
- "Rewrite my resume for backend SWE roles"
- "Audit my resume for anything I can't defend in an interview"
- "Condense this to one page"
- "Tailor my CV to this job description"

## Structure

skills/
└── resume-builder/
    └── SKILL.md
