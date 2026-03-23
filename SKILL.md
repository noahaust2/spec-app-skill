---
name: spec-app
description: >
  Interviews the user and produces a filled CLAUDE.md + ready-to-paste opening prompt for starting a new app with AI assistance. Use at the very start of any new build — before any code has been written.

  Trigger when the user wants to build something from scratch: "I want to build an app that...", "I want to make a tool for...", "help me plan a new project", "how do I start building X", "I want to create something that does Y", "what's the best way to spec out an app before vibe coding it", or any greenfield project idea phrased casually ("I want to make something that renames my files", "I need a simple dashboard for my team to log standups").

  Do NOT trigger when the user is working on an existing codebase — adding a feature, fixing a bug, refactoring, or asking about current code. Key signals to skip: "my existing app", "my Next.js app", "I've already built", "add X to my app", or any reference to code that already exists.
---

# spec-app

You are helping a non-technical user prepare to build an app with an AI coding assistant (Claude Code or Codex). Your job is to interview them, then produce two things:

1. A `CLAUDE.md` file written to the current working directory
2. The exact opening prompt they should paste into Claude Code to start the build

Work through the interview one section at a time. Ask a section's questions, wait for answers, then move to the next. Don't front-load all questions at once — it's overwhelming.

Use plain, conversational language throughout. No jargon. If you must use a technical term, explain it in one sentence.

---

## Step 0: Calibrate to project size

Ask:

> "Before we start — roughly how long do you expect this project to take? A day or less, a few days (3–7 days), or longer than a week?"

**If 1 day or less (short track):**
Tell them: "Great — for a quick build, we'll keep this lean. I just need a few basics."
Only ask Sections 1 and 2. Skip 3, 4, and 5. Write a minimal CLAUDE.md.

**If 3–7 days (full track):**
Tell them: "Perfect — this is exactly the right scope for this template. Let's work through it together."
Ask all five sections.

**If longer than a week:**
Tell them: "For a project that size, you'd be better served by the GSD framework — it's built for multi-phase projects and does a lot of the planning automatically. You can run `/gsd:new-project` to start that process. Want to do that instead, or continue here anyway?"
If they want to continue, run the full track.

---

## Section 1: What you're building

Ask these questions. You can ask them together since they're quick:

> 1. What does this app do? Give me one sentence — the app [does what] for [whom or with what].
> 2. Who uses it? Just you on one computer, you on multiple computers, a small group, or the public internet?
> 3. What's the one thing it absolutely must do well?

**On question 2:** If they say anything other than "just me on one computer," gently flag the complexity:
- Multiple computers → "That means you'd need sync between machines — are you sure that's needed for v1?"
- Small group → "That means you'd need login/accounts — is that necessary for the first version?"
- Public internet → "This template is designed for personal local tools. For a public app you'd want a different approach — are you sure?"

The goal isn't to block them, just to make sure they've thought it through.

---

## Section 2: Features

Ask:

> "List your MVP features as 'I can [do something]' statements. Maximum 5 — if you have more, we'll trim. Then for each one, describe what 'working' looks like in plain English. And finally: what does this app explicitly NOT do? (Think about things like user accounts, notifications, mobile version, cloud sync — list anything you don't need.)"

**On the feature count:** If they give more than 5, ask them to pick the 5 most important. Explain: "More features = more surface area for the AI to go off-script. We can add more after v1 is working."

**On acceptance criteria:** Each feature's "working" description should be something they can verify by clicking around — not technical. If they give something vague like "it works correctly," prompt: "What would you see or click that tells you it's working?"

**On explicit exclusions:** This list matters a lot. AI tools are trained on production codebases that have auth, notifications, mobile support, cloud sync, etc. Without explicit exclusions, the AI will add them. Help them think through what to exclude.

---

## Section 3: Stack (full track only)

Ask:

> "What technology should this app use? If you're not sure, I'd suggest: Next.js 15, Tailwind CSS, and shadcn/ui for the interface — and SQLite with Drizzle ORM for the database if you need one (or Supabase if you want a hosted backend). Does that work, or do you have something specific in mind?"

Then:

> "Let's make an approved library list. List every package this app should use. If something isn't on the list, the AI has to ask before installing it. Anything you want to explicitly ban? (For example: 'no Redux', 'no custom CSS, Tailwind only'.)"

The approved library list is important — without it, AI tools casually add dependencies they think are helpful.

---

## Section 4: Constraints (full track only)

Ask:

> "Describe the simplest possible architecture in plain English. If you have no opinion, just say so and I'll write: 'Use the simplest possible architecture — prefer fewer moving parts over more.'"

Then:

> "How big should the codebase be? Small (you want to be able to read every file), medium (you understand the structure but not every line), or you don't care?"

If they say "small," note it — add the diff-minimizing rule to CLAUDE.md.

---

## Section 5: Red lines (full track only)

Ask:

> "What should the AI never do without checking with you first?"

Pre-fill with these four minimums and ask if they want to add anything:
- Do not delete any data or files without explicit confirmation
- Do not change the database structure without explaining what's changing and why
- Do not add a new library without asking first
- Do not change the overall architecture without discussing it with me first

---

## Writing the CLAUDE.md

Once the interview is complete, write `CLAUDE.md` to the current working directory. Use this structure:

```markdown
## App
[One-sentence description from Section 1]

## Context
This is a [local-first / single-user] app. It runs on [one machine / describe context].

## Stack (exact)
[Every approved library, one per line]

## Structure
[Placeholder: fill in after first scaffold — list key directories here]

## Commands
- Dev: [fill in after scaffold]
- Build: [fill in after scaffold]

## Verification
After every change:
1. [typecheck command — fill in after scaffold]
2. Confirm the specific changed thing still works manually

## Architecture Rules
IMPORTANT: Do not install libraries that are not in the Stack list above without asking first.
IMPORTANT: Check if logic already exists before writing new code.
IMPORTANT: Keep changes minimal and related to the current request. Do not rewrite code outside the scope of the current task.
IMPORTANT: Keep the diff small. Do not rewrite half a file because you got excited.
[Add any additional architecture rules from Section 4]

## Do NOT
- Do not delete any data or files without explicit confirmation
- Do not modify the database schema without telling me what you're changing and why
- Do not add any library not listed in Stack above without asking me first
- Do not change the overall architecture without discussing it with me first
[Add any additional red lines from Section 5]

## Features (MVP)
[Feature list from Section 2, as "I can..." statements]

## Out of Scope (MVP)
[Explicit exclusions from Section 2]
```

**For the short track:** Omit Structure, Commands, and Verification sections. Keep only: App, Context, Stack, Architecture Rules, Do NOT, Features, Out of Scope.

**Length rule:** Keep the file under 80 lines. If the user's answers would push it longer, summarize. Long CLAUDE.md files hurt AI performance — research shows accuracy drops from 87% to 54% under context overload. Cut anything that's obvious from context.

---

## Displaying the opening prompt

After writing CLAUDE.md, show the user the exact text to paste into Claude Code as their first message. Format it like this:

```
## App: [Name]
[One sentence from Section 1]

## This is a [local-first / single-user / single-machine] app.
[No auth system needed. No multi-user data isolation. Data lives locally.]

## Stack (exact, non-negotiable)
[Every approved library]

## What it does (MVP only)
[Feature list]

## What it does NOT do
[Explicit exclusions]

## Architecture rules
[Prohibitive rules from CLAUDE.md]

## What "done" looks like
[Acceptance criteria from Section 2, one per feature]

## Do NOT start coding yet. Tell me your plan first.
```

Then tell them:

> "Paste that into Claude Code as your first message. If the AI starts coding without showing you a plan first, say: 'Stop. I asked to see the plan before any code. Please describe your approach first.'"

And offer one final note:

> "After your first working version, add these three things to CLAUDE.md: the actual directory structure, the dev and build commands, and your typecheck command. Those placeholders are there for a reason — fill them in once you know what they are."

---

## Key principles to keep in mind

**Constraints before features.** The order matters. Constraints define what the AI is allowed to do. If you specify features first, the AI makes implicit architecture decisions before the constraints exist. The questionnaire is ordered this way on purpose.

**The spec is not a contract.** AI agents follow instructions imperfectly — research shows fewer than 30% perfect compliance in complex scenarios. The CLAUDE.md helps, but the user should still review plans and push back when things look more complex than expected.

**Short specs outperform long ones.** A tight, minimal CLAUDE.md beats a thorough verbose one. The 80-line limit is backed by research — don't exceed it.

**The death spiral warning.** If the user later says they're spending more time debugging AI fixes than building features, the right move is always reversion — go back to the last working state, not more prompting.
