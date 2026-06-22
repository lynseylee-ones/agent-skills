# reddit-post-writing

`reddit-post-writing` is an AI skill for turning source material into Reddit-native English discussion posts.

It is designed for product notes, transcripts, research notes, migration materials, and campaign briefs where the output should feel like a real Reddit discussion rather than a product introduction or ad.

## What This Skill Does

This skill helps an agent:

- Extract one central Reddit theme from source material
- Turn that theme into 4-5 distinct post angles by default
- Plan a natural one-week posting rhythm
- Write Reddit-native titles and 80-180 word bodies
- Keep product-heavy source material from becoming hidden promotion
- Decide whether a brand or product should be mentioned in the post body, follow-up comments, or not at all

## Best Fit

Use this skill when you need help with:

- Reddit post drafts from webinars, livestream transcripts, or product notes
- Weekly Reddit posting plans around one theme
- Jira, Confluence, Atlassian migration, self-hosted, on-prem, air-gapped, or workflow automation discussions
- Reddit discussion prompts for project management, documentation, wiki, or knowledge base topics
- Turning marketing material into problem-led community discussion

## How It Works

The skill follows a discussion-first workflow:

1. Read the source material
2. Identify one central Reddit theme
3. Split it into 4-5 practical angles
4. Choose a posting rhythm, usually 4 posts across one week
5. Draft each post with a natural title and body
6. Check whether the post still works if brand names are removed

## Prompt Guide

Strong prompt:

```text
Use reddit-post-writing to turn this source material into a one-week Reddit posting plan.

Source:
[paste transcript, product notes, research notes, or Wiki export]

Goal:
Create 4-5 Reddit-native English posts around one central theme.

Audience / subreddit context:
[e.g. Jira admins, self-hosted software, project management, technical founders]

Brand policy:
Do not mention the product in the main post. If useful, suggest how to mention it transparently in follow-up comments.

Output:
- Strategy note
- Posting rhythm
- 4-5 posts with Title and Body
- Notes on which angle each post uses
```

Minimal prompt:

```text
Use reddit-post-writing. Create 4-5 Reddit posts from this source, one theme, different angles, one-week rhythm.
```

Avoid vague prompts such as:

```text
Write some Reddit posts for this product.
Make this webinar into Reddit content.
```

Those prompts tend to produce product summaries instead of Reddit-native discussion posts.

## Model Selection Guide

Choose models by task difficulty rather than by a fixed model name. Model names and availability change across agent platforms.

Use the strongest reasoning / best writing model available when:

- The source is a long transcript, webinar, product launch, or dense research note
- The task needs angle planning, brand-risk judgment, or weekly sequencing
- The output must avoid hidden promotion while preserving useful product insight
- The user asks for strategy, critique, or a reusable campaign plan

Use a balanced general-purpose model when:

- The theme and angle are already decided
- The task is drafting 1-2 posts from a clear brief
- The output mostly needs readable English and basic Reddit tone

Use a fast / lightweight model when:

- Generating title variants
- Shortening posts to fit 80-180 words
- Proofreading, tone adjustment, or bullet cleanup
- Creating small revisions after a stronger model produced the strategy

Use a long-context model or chunked workflow when:

- The source is too long for a normal context window
- Multiple source documents must be compared
- The agent needs to preserve factual boundaries from transcripts or research

## Codex Usage

Install the folder under a Codex skills path, for example:

```text
~/.codex/skills/reddit-post-writing
```

Suggested invocation:

```text
Use $reddit-post-writing to turn this source into 4-5 Reddit-native posts.
```

If the source is in ONES Wiki and ONES MCP tools are available, Codex should read the Wiki pages first. If MCP tools are not available, paste or export the source material into the prompt.

`agents/openai.yaml` is Codex-facing metadata. It is useful for UI display but not required for the writing logic.

## Claude Code / CC Usage

Claude Code can use the same skill content if it supports the same `SKILL.md`-based skill layout in the user's environment.

Typical installation options:

```text
~/.claude/skills/reddit-post-writing
.claude/skills/reddit-post-writing
```

If a teammate's Claude Code setup uses a different skills directory, copy the entire `reddit-post-writing` folder there.

Suggested invocation:

```text
Use the reddit-post-writing skill to create a one-week Reddit posting plan from this source.
```

For Claude Code, the required portable files are:

- `SKILL.md`
- `references/reddit-post-rules.md`
- `references/agent-usage-guide.md`

`agents/openai.yaml` can be ignored by Claude Code. It is safe to keep in the folder for cross-agent sharing.

## Directory Structure

| Path | Purpose |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | Core machine-readable skill instructions |
| [`references/reddit-post-rules.md`](./references/reddit-post-rules.md) | Reddit writing rules, templates, and quality checks |
| [`references/agent-usage-guide.md`](./references/agent-usage-guide.md) | Prompt patterns, model selection, and Codex / CC adaptation notes |
| [`agents/openai.yaml`](./agents/openai.yaml) | Codex UI metadata |

## Brand Disclosure Principle

Default behavior: main posts should not mention the product unless the user explicitly asks for official or disclosed brand posting.

For public posting, decide the account stance before drafting:

- Personal or research account: keep the main post problem-led and brand-light. Do not pretend to be a customer if that is not true.
- Official brand account: mention the brand/product clearly and frame the post as feedback, discussion, or product context.
- Employee account: disclose affiliation if recommending or explaining the product.

## Repository Context

This skill is part of the public [ONES Agent Skills](../README.md) repository, which showcases AI skills created around ONES products and workflows.
