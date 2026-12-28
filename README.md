# resume-writing

A Claude Code plugin that reviews, rewrites and tailors resumes for software and other tech
jobs. It draws on free guides by people who have hired for or recruited into tech roles; see
[the sources](skills/write/references/sources.md).

It won't make up numbers. When a bullet needs a metric you haven't given, Claude asks for it
or describes the work without one.

## Install

```
/plugin marketplace add nickdemianchuk/resume-writing
/plugin install resume-writing@resume-writing
```

To try it from a clone, run `claude --plugin-dir .` in the repo.

It works alone, but pairs well with
[human-writing](https://github.com/nickdemianchuk/human-writing), which covers plain wording
in general. Where the two differ on format, the resume rules win.

```
/plugin marketplace add nickdemianchuk/human-writing
/plugin install human-writing@human-writing
```

## Use

Claude loads the skill on its own when you work on a resume. You can also call it:

```
/resume-writing:write review resume.md
/resume-writing:write rewrite the bullets for my last two jobs in resume.tex
/resume-writing:write tailor resume.md to job-posting.txt
```

## Keep personal details out of this repo

This repo is public and holds general rules only. Keep your resume, work history and job
targets in a private repo and install the plugin there.
