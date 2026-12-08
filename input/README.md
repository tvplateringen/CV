# Input: start from what you already have

You don't have to start your resume from scratch. The best bullets come from material you already have: feedback other people wrote about you, numbers from your projects, and the job you're applying for. Put that material in this folder and the skill reads it first. Then it only asks you about what's missing.

> **Your files stay private.** Everything in `input/` is ignored by git except this README and the `examples/` folder. You can put personal documents here without pushing them by accident. Check `git status` before you commit anyway.

## What to put here

| Input | Why it helps | Example |
| --- | --- | --- |
| **Current CV or LinkedIn export** | Gives the skill your work history, dates and skills, so you don't have to type them again | — |
| **Reference letters** (*werkgeversverklaring*, *Arbeitszeugnis*, recommendation letters) | Someone else's description of your responsibilities, usually in formal, credible wording | [reference-letter.md](examples/reference-letter.md) |
| **Performance reviews and peer feedback** | Achievements, metrics and strengths you may have forgotten, written by people who saw your impact | [performance-review.md](examples/performance-review.md) |
| **Target job descriptions** | Keywords and priorities to tailor the resume to (see `skill/references/ats-and-keywords.md`) | [job-description.md](examples/job-description.md) |
| **Your own notes on your experience** | Projects, numbers and context in your own words. Rough notes are fine | [experience-notes.md](examples/experience-notes.md) |
| **Output from other tools** | For example, the experience database and numbers card from an AI interview-prep workflow. These are already story-based and quantified, so they convert well into bullets | — |

Any readable format works: `.md`, `.txt`, `.docx` or `.pdf`. Use clear file names, such as `2024-performance-review-acme.pdf` or `jd-senior-analyst-fietsly.md`.

## How to use it

- **Claude Code:** put your files in `input/` and ask: *"Build my CV using the files in input/"* or *"Tailor my CV to input/jd-company.md"*.
- **Claude.ai:** attach the same files to the chat, or add them to a Project, and ask the same question.

The skill then:

1. Reads all the input and extracts roles, dates, achievements, metrics, domain context and useful wording
2. Turns feedback and reference-letter phrasing into XYZ-style bullets (for example, the gerund style of a reference letter, *"Establishing a monitoring process…"*, becomes *"Established…, reducing … by X%"*)
3. Lists what it found and what's missing, such as unclear dates, numbers you haven't given yet or missing domain context
4. Asks only about those gaps

## Tips

- **Remove other people's personal details** (manager names, signatures, colleagues' feedback about themselves) if you don't need them.
- **Don't include confidential company information**, such as unreleased revenue figures or internal project code names. A resume can't use them anyway.
- **Use numbers you can defend in an interview.** The skill marks estimates as estimates and asks you to confirm them.

## Examples

The files in [`examples/`](examples/) belong to **Sanne Bakker, a fictional Senior Product Analyst** at **Fietsly, a fictional bike-subscription company** in Utrecht. They show the kind and level of detail that helps most. All names, companies and numbers are made up.

The top-level [`examples/`](../examples/) folder holds sample *output*: finished resumes.
