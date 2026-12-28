---
name: write
description: Write, review, rewrite or tailor a resume or CV for software engineering and other tech jobs, including FAANG and big tech. Use whenever working on a resume, CV, work-experience bullets, a resume summary or skills section, when matching a resume to a job posting, or when asked why a tech resume isn't getting interviews. Not for cover letters or LinkedIn posts.
---

# Write a tech resume

A resume has one job: to get the candidate a first call. The first reader may give it a few
seconds, so the best evidence for this role has to be easy to find, and all of it has to
hold up in an interview.

## Facts come first

- Never invent or estimate a metric, title, date, employer, technology or scope. This holds
  even when the user asks for "stronger" bullets.
- If a bullet has no number, ask for one. If you can't ask, or there isn't one, describe the
  real scope: what it was, who used it, what changed.
- Claim the candidate's own part. Use "led" only if they led. If the source says "helped" or
  "we", ask what they did.
- Keep the user's meaning when you rewrite. List anything you couldn't verify.

## Pick the job

**Review.** Report the few problems that most hurt the candidate's chances, in order, each
with the line it applies to and a fix. Don't edit the file unless asked.

**Rewrite.** Work on the most recent and relevant roles first. Read
`${CLAUDE_SKILL_DIR}/references/bullets.md` before you change bullets.

**Tailor.** Do this against a real job posting:

1. List the posting's must-haves, then its nice-to-haves.
2. Match each to evidence in the resume, or in a longer master version if there is one.
3. Move matching evidence up, and use the posting's term where it means the same thing.
4. Report requirements with no evidence as gaps. Don't add a skill to close one.

Work on a copy when tailoring, so the original stays complete.

For layout, length, section order or file format, read
`${CLAUDE_SKILL_DIR}/references/format.md`.

## Before you start

Find the target role, the level and the country. Read the whole resume, and any project
instructions on how it's built. Ask only for what you can't find and need. If the resume is
generated from LaTeX, HTML or data, edit the source and leave the output alone.

## Core rules

- Write experience and projects as bullets. Start each with a past-tense verb (present tense
  for current work) and leave out "I".
- Say what changed, by how much, and what the candidate did to cause it. The order can vary.
- Put the strongest bullet first in each role. Give recent roles more bullets than old ones.
- Name technologies where they were used, so a skills list has evidence behind it.
- Don't rate skills with "expert", "proficient", bars or stars.
- Cut claims anyone could make: "team player", "fast learner", "passionate".
- Use a single column in a plain layout.

## With the human-writing plugin

If the `human-writing:write` skill is available, use it for wording. Its rules on facts and
plain words apply in full. Where the two disagree on form, follow this skill:

| human-writing | In a resume |
|---|---|
| Paragraphs by default | Bullets, except in the summary |
| Varied sentence length | Parallel bullets that open with a verb |
| No trailing "-ing" phrases | Keep one that states a measured result ("cutting latency 40%"); cut one that doesn't ("ensuring reliability") |
| No bold labels | Fine for skill groups, employers and titles; not for scattered keywords or numbers |
| No headings over short text | Standard section headings are expected |

Its checker may warn about these. Ignore those warnings and fix the rest.

## Before you finish

1. Compare every number, date, title and technology with the source.
2. Ask of each bullet whether the candidate could talk about it for two minutes.
3. Check that tense, date format and punctuation are consistent and links work.
4. If you can build the file, look at the rendered pages and check the length. Extract the
   text from the PDF and make sure it reads in order.
5. Tell the user what changed, what you still need from them, and any gaps against the
   posting. Keep these notes out of the resume.
