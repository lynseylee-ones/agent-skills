---
name: reddit-post-writing
description: Turn source material, transcripts, product notes, migration notes, or research into Reddit-native English discussion posts. Use when the user asks to create Reddit posts, Reddit copy, Reddit post angles, weekly Reddit posting plans, or to apply a Reddit post creating rule/template, especially for self-hosted, open-source, on-prem, offline, air-gapped, Jira, Confluence, Atlassian alternative, project management, wiki, knowledge base, workflow automation, and migration topics.
---

# Reddit Post Writing

## Core Rule

Write Reddit posts as concrete user questions, research notes, or experience discussions, not as ads, product pages, or SEO articles. If the source is product-led, first extract the underlying user problem and constraints, then draft from the perspective of someone evaluating a real situation.

For detailed templates, phrasing rules, and quality checks, read `references/reddit-post-rules.md`.

For prompt patterns, model selection, and Codex / Claude Code adaptation notes, read `references/agent-usage-guide.md` when the user asks to share, install, onboard teammates, or tune agent usage.

## Workflow

1. Read the user's source material first. If the user gives ONES Wiki URLs, use the relevant ONES MCP page reader before drafting.
2. Identify one task-level theme. A task should map to one main Reddit theme, even if it produces multiple posts.
3. Split that theme into 4-5 distinct Reddit-native angles by default. Use fewer only when the user asks for a single post.
4. Plan a natural posting rhythm. For a one-week plan, prefer 4 posts across the week instead of daily posting unless the user requests otherwise.
5. Draft each post with a specific title and body. Keep each body around 80-180 English words and use 3-6 bullets only when useful.
6. End each post with a question that invites real experience, not a generic recommendation request.

## Product-Led Source Handling

When the source describes a branded product or capability, do not automatically put the product name in the main Reddit post. Decide based on intent:

- For organic discussion or research-style posts, keep the main post brand-light or brand-free. Discuss the real pain point and constraints first.
- If the user wants official brand posting, product announcement, or transparent feedback collection, mention the product clearly and avoid pretending to be an ordinary user.
- If the post is brand-free, reserve product details for follow-up comments only when they are contextually relevant and can be disclosed transparently.

This rule comes from the Reddit boundary that main posts should not read like ads or hidden promotion. It is especially important when converting webinars, demos, landing pages, release notes, or product introductions.

## Default Output

Unless the user specifies another format, produce:

- A short strategy note explaining the chosen theme and posting rhythm.
- 4-5 post drafts, each with `Title:` and `Body:`.
- Optional sequencing labels such as `Day 1`, `Day 3`, `Day 5`, `Day 7`.
- A brief note on whether the brand/product should be mentioned in the post body, comments, or not at all.

## Prompt Guidance

When a user asks for Reddit posts from source material, ask for missing inputs only if they materially change the result. Useful inputs are: source material, target subreddit or audience, desired posting window, brand disclosure preference, and whether the account is personal, official, or research-oriented.

If the user does not specify these, assume a research-oriented, brand-light discussion format and disclose that assumption briefly.

## Angle Patterns

Choose angles that sound like different real Reddit discussions, not repeated variants of the same ad:

- Broad pain point discussion: "What is the hardest part of replacing Jira?"
- Migration-specific question: "How do teams migrate ScriptRunner-style workflows?"
- Constraint scenario: "How does this work on-prem or in restricted environments?"
- Governance and maintainability: "How do teams keep workflow automation manageable?"
- Tool evaluation or comparison: "What are people actually using for this workflow?"
- AI-assisted workflow question: "Has anyone used AI to convert old automation rules?"

## Quality Bar

Before finalizing, check that each draft:

- Sounds like a Reddit user, not a brand account.
- Has a concrete scenario or constraint.
- Mentions current tools, known options, or existing pain where appropriate.
- Avoids product slogans and perfect comprehensive claims.
- Invites stories, tradeoffs, and lessons learned.
- Can still make sense if all brand names are removed.
