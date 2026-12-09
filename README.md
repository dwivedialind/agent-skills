# agent-skills

A collection of Agent Skills (`SKILL.md`) for Claude Code and other agents that support the Agent Skills format.

## Install

Install all skills:

```bash
npx skills add dwivedialind/agent-skills --all
```

Or install one skill:

```bash
npx skills add dwivedialind/agent-skills --skill resume-builder
```

List what's available without installing:

```bash
npx skills add dwivedialind/agent-skills --list
```

## Skills

### resume-builder

Builds, audits and tailors ATS-friendly resumes where every claim holds up in an interview.

- Rewrites or builds a resume (one page by default for under 7 years of experience)
- Audits every claim for factual grounding: no invented metrics, accurate scope attribution, no orphan skills or overclaimed architecture
- Tailors the resume to a target role or job description
- Runs a line-by-line proofread and ATS keyword check
- Generates an interview defense checklist mapping each skill and bullet to the concepts and stories you should be ready to discuss

Example prompts:
- "Rewrite my resume for backend SWE roles"
- "Audit my resume for anything I can't defend in an interview"
- "Condense this to one page"
- "Tailor my CV to this job description"

### x-thread-writer

Turns rough notes, build logs, stories or articles into X (Twitter) threads and single posts using proven hook frameworks.

- Audits your input for audience, subject, benefit and proof before drafting
- Writes the hook tweet using six opener styles and six hook patterns
- Structures the thread with numbered tweets, a 280-character check and links kept out of tweet 1
- Falls back to a single post when you only have one or two points
- Suggests a visual for the first tweet

Example prompts:
- "Turn these notes into an X thread"
- "Improve the hook on this tweet"
- "Write a build-in-public post about what I shipped today"

Each skill lives in its own folder under `skills/`, and the folder name matches the `name` in its `SKILL.md` frontmatter.

## License

MIT
