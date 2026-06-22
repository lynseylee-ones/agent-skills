# Agent Usage Guide

Use this guide when sharing `reddit-post-writing` with teammates or adapting it for different AI coding agents.

## Recommended Prompt Shape

Use prompts that provide source, audience, disclosure stance, and output format.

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

These prompts tend to produce product summaries instead of Reddit-native discussion posts.

## Model Selection

Choose models by task difficulty rather than by a fixed model name. Public model names and availability change, so teammates should use the closest model class available in their agent environment.

Use the strongest reasoning / best writing model available when:

- The source is a long transcript, webinar, product launch, or dense research note.
- The task needs angle planning, brand-risk judgment, or weekly sequencing.
- The output must avoid hidden promotion while still preserving the useful product insight.
- The user asks for strategy, critique, or a reusable campaign plan.

Use a balanced general-purpose model when:

- The theme and angle are already decided.
- The task is drafting 1-2 posts from a clear brief.
- The output mostly needs readable English and basic Reddit tone.

Use a fast / lightweight model when:

- Generating title variants.
- Shortening posts to fit 80-180 words.
- Proofreading, tone adjustment, or bullet cleanup.
- Creating small revisions after a stronger model produced the strategy.

Use a long-context model or chunked workflow when:

- The source is too long for a normal context window.
- Multiple source documents must be compared.
- The agent needs to preserve factual boundaries from transcripts or research.

Do not ask a small model to make the first strategic pass on a product-heavy source. That is where hidden-ad tone, overclaiming, and repetitive post angles are most likely.

## Codex Adaptation

Codex can use this skill directly when the folder is installed under a discoverable skills path, such as:

```text
~/.codex/skills/reddit-post-writing
```

Suggested invocation:

```text
Use $reddit-post-writing to turn this source into 4-5 Reddit-native posts.
```

If the source is in ONES Wiki and the relevant MCP tools are available, Codex should read the Wiki pages first. If MCP tools are not available, paste or export the source material into the prompt.

`agents/openai.yaml` is Codex-facing metadata. It is useful for UI display but not required for the writing logic.

## Claude Code / CC Adaptation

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

## Brand Disclosure Rules

For public posting, decide the account stance before drafting:

- Personal or research account: keep the main post problem-led and brand-light. Do not pretend to be a customer if that is not true.
- Official brand account: mention the brand/product clearly and frame the post as feedback, discussion, or product context.
- Employee account: disclose affiliation if recommending or explaining the product.

Default behavior for this skill: main posts should not mention the product unless the user explicitly asks for official or disclosed brand posting.

## Output Review Checklist

Before sharing drafts with teammates, verify:

- There is one central theme, not five unrelated topics.
- The plan contains 4-5 distinct angles by default.
- Each post reads like a Reddit discussion, not a product description.
- Product names are absent from main posts unless disclosure is intentional.
- The model did not invent fake user experience.
- The ending asks for lived experience, tradeoffs, or lessons learned.
