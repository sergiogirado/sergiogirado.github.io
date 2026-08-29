---
name: fit-for
description: 'Tailor Sergio''s resume (index.html) to a specific job description. Pass a job posting URL or pasted job description text as args. Creates a new branch named company/job-name, then edits index.html to emphasize the real experience/skills that match the posting — no fabrication.'
license: MIT
---

# Fit For

Tailor this repo's single-page resume (`index.html`) to a specific job posting, on its own branch, without ever inventing experience that isn't real.

## When to use

The user invokes this with a job description — either a URL to fetch or text pasted directly in the chat — and wants the resume optimized to better match that role.

## Inputs

- `args` (or the chat message) contains either:
  - A URL to a job posting → fetch it with WebFetch to get the job description text.
  - Pasted job description text → use it directly.
- If neither a URL nor enough text is present, ask the user to provide the job posting.

## Workflow

### 1. Get the job description

If given a URL, fetch it (WebFetch) and extract the plain job description: company name, job title, required/preferred skills, responsibilities, seniority level, tech stack, keywords. Job boards often wrap content in heavy JS/boilerplate — pull out just the substantive posting text.

### 2. Derive the branch name

From the company name and job title, derive `company/job_name`:
- Lowercase, kebab-case each segment (e.g. `Shuttle Labs` + `Senior Front-End Engineer` → `shuttle-labs/senior-front-end-engineer`).
- Strip punctuation, keep it short and readable.
- If the company name can't be determined confidently, ask the user rather than guessing.

### 3. Create the branch

Before branching:
- `git status` — if there are uncommitted changes, stop and ask the user how to proceed (stash/commit/abort) rather than branching over them.
- Make sure you're branching from an up-to-date `main`: `git checkout main`, `git pull`, then `git checkout -b company/job_name`.

### 4. Analyze fit

Read `index.html` (the resume) and compare against the job description:
- Which existing skills/technologies/achievements are a strong match? These should be surfaced earlier/more prominently.
- Which real experience is relevant but currently under-emphasized or buried in prose?
- Which requirements in the posting genuinely aren't covered by Sergio's background? Note these as honest gaps — do not paper over them with invented content.

### 5. Tailor the resume — ground rules

**Never fabricate.** Do not add employers, dates, titles, degrees, technologies, or achievements that aren't already true and already present somewhere in the CV or well-established fact about Sergio. Tailoring means re-emphasis and honest framing, not invention.

What's fair game to edit in `index.html`:
- `<title>` and meta description/OG/Twitter tags — rephrase using the target job title and the most relevant real skills, keep them truthful.
- The `Profile` paragraph — rewrite to foreground the experience most relevant to this posting, using only facts already in the CV.
- The `Skills` section — reorder items/subsections so the most relevant real skills appear first; rephrase labels to match the posting's terminology where it's a genuine synonym (e.g. "Web Development" vs "Frontend Engineering") without claiming new capabilities.
- Employment history bullets — reorder or rephrase existing achievements to lead with what's most relevant; adjust wording for emphasis. Do not alter dates, employers, or invent new bullets describing work that didn't happen.
- The `jobTitle` in the JSON-LD block — only if it's a fair reflection of Sergio's actual role, not a copy of the target posting's exact title if that would misrepresent seniority/scope.

What NOT to touch: contact details, employer names/dates, education, languages — these are facts, not framing.

Preserve the existing semantic structure and CSS classes (`cv-section`, `cv-subsection`, `skills-list`, `skills-detail`, `main-item`, `achievements`, etc.) and the look defined in `styles.css` — this is a content/emphasis pass, not a redesign.

### 6. Wrap up

- Summarize what was changed and why it maps to the job description.
- Call out any real gaps between Sergio's background and the posting's requirements — surface these honestly rather than silently hiding them.
- Leave the changes uncommitted on the new branch for review, and ask before committing/pushing (per standard repo practice) — don't commit automatically.
