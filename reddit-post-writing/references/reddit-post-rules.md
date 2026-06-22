# Reddit Post Rules

These rules are distilled from the ONES Wiki page "Reddit Post 创作模板和规则". Use them when drafting Reddit-native posts from source material.

## Positioning

Reddit posts should feel like:

- A peer starting a practical discussion.
- A user or evaluator with real constraints.
- Someone who has done some research but needs community experience.
- A specific scenario, not a generic product category essay.

Avoid posts that feel like:

- Brand marketing copy.
- Product introductions or feature lists.
- SEO articles.
- Complete white papers.
- Overly polished AI-generated summaries.

## Strong Context Signals

Use concrete constraints and scenarios such as:

- self-hosted
- open-source
- on-prem
- offline
- air-gapped
- no cloud
- regulated environment
- data residency
- compliance
- budget pressure
- small team
- Jira alternative
- Confluence alternative
- Atlassian migration
- documentation, wiki, or knowledge base

## Post Perspectives

### Real User

Use for recommendations, migration discussion, and pain-point collection.

Structure:

```text
We're currently using [tool], but [pain point].
The main constraints are [constraints].
Has anyone handled this in practice?
```

### Evaluator

Use for candidate-tool research.

Structure:

```text
I've looked at [tool A], [tool B], and [tool C], but websites do not show how they hold up in real teams.
What worked, what became painful, and what should I avoid?
```

### Migration Pressure

Use for Atlassian Server, Jira, Confluence, Data Center, or Cloud-pressure topics.

Structure:

```text
With [change/event], I'm trying to understand what teams are actually doing in practice.
The concerns are [cost/data/workflows/permissions/history].
For teams that migrated, what worked and what failed?
```

### Restricted Environment

Use for on-prem, offline, air-gapped, regulated, or no-cloud scenarios.

Structure:

```text
Cloud tools are not an option for us.
How do teams handle [workflow] when everything has to run on-prem or inside a restricted network?
```

### Experience Sharing

Use for notes from testing or comparisons. Keep it tentative and invite correction.

Structure:

```text
I've been comparing a few tools for [use case].
These are my rough notes so far.
Curious if others had different experiences or if I missed something.
```

### Pain-Point Discussion

Use when the post should ask about the messy real-world part instead of asking for recommendations.

Structure:

```text
I've seen a lot of discussion about [tool/category], but less about what becomes painful in real environments.
For teams dealing with [scenario], was the hardest part [A], [B], [C], or something else?
```

## Post Types And Templates

### Recommendation

Title patterns:

```text
Any good [tool category] for [specific use case]?
What are the best [self-hosted/open-source/offline] [tool category]?
Does anyone have recommendations for [tool category]?
```

Body pattern:

```text
I'm looking for [tool category] for [team/use case].
We currently use or have tried [current tool].
The main issue is [pain point].

Ideally it should support:
- [requirement 1]
- [requirement 2]
- [requirement 3]

What are you using, and what would you recommend?
```

### Migration Alternative

Title patterns:

```text
With [product/event] gone, what are people actually moving to?
What are your options now that [vendor] is changing [product]?
Looking for on-prem alternatives to [tool A] / [tool B]
```

Body pattern:

```text
With [event/change], we're trying to understand what teams are actually doing in practice.

Some teams seem to be moving to [option A].
Others are considering [option B/C].
But for us, the main concerns are:
- [cost]
- [data residency]
- [migration complexity]
- [permissions/workflows/history]

For teams that have already migrated, what worked, what didn't, and what would you avoid?
```

### Constraint Scenario

Title patterns:

```text
Good [tool category] for an air-gapped environment?
Free open-source [tool category] I can use 100% offline?
Any [tool category] with no limitations for self-hosted version?
```

Body pattern:

```text
I need something for [specific restricted environment].
The main constraint is [offline/on-prem/no cloud/compliance/budget].

Nothing too fancy, but it needs to handle:
- [basic function]
- [security/privacy requirement]
- [workflow requirement]

Has anyone used something similar in this kind of setup?
```

### Comparison

Use carefully because it can look like content marketing.

Title pattern:

```text
Best [tool category] by use case, based on what I've tested so far
```

Body pattern:

```text
I've been comparing a few [tool category] tools for [use case], and thought these notes might be useful.

For [scenario 1], [tool A] seems strong because [reason].
For [scenario 2], [tool B] seems better because [reason].
For [scenario 3], [tool C] looks promising, but I'm not sure how it holds up in real usage.

I'm still testing, so curious if others have had different experiences or if there are tools I should add to the list.
```

### Real Experience Collection

Title patterns:

```text
What are people actually using for [workflow]?
What's everyone's favorite [tool category]?
Which [tool] do you use the most as a [role]?
```

Body pattern:

```text
I know there are many tools in this space, but I'm more interested in what people actually use day to day.

For context, I'm working on [role/team/use case].
I care most about [criteria].

What do you use, what do you like about it, and what would you change?
```

## Title Rules

- Make the title sound like a natural question.
- Include a concrete constraint when possible.
- Keep titles around 8-15 English words.
- Avoid "ultimate", "best enterprise-grade AI-powered", and other SEO-like phrases.

Useful patterns:

```text
Any good [category] for [scenario]?
What are people using for [workflow]?
With [tool/event] gone, what are teams moving to?
Looking for [deployment model] alternatives to [tool]
Does anyone have experience with [category] in [environment]?
```

## Body Rules

- Start with context: who, current tool, why change, and constraints.
- List 3-6 requirements or questions, not a full PRD.
- Mention tools already researched when useful.
- Ask for real experiences, not just recommendations.
- Keep language conversational and slightly uncertain.
- Keep the body around 80-180 English words.

Useful phrasing:

```text
I'm trying to figure out...
Has anyone used...
I'm curious what people are actually using...
Would love to hear real experiences...
Maybe I'm missing something...
It's hard to tell from websites alone...
What broke, what surprised you, and what would you do differently?
```

Avoid phrasing:

```text
This solution empowers modern teams...
The ultimate replacement for Jira...
Our platform provides...
Check out our product...
We solve all these problems...
```

## One Theme, Multiple Posts

For a single source or task, default to one central theme and 4-5 separate Reddit posts. Each post should use a different angle and a different discussion question.

For a one-week publishing rhythm, prefer:

- Day 1: broad pain-point discussion.
- Day 3: migration or workflow-specific question.
- Day 5: restricted environment or deployment constraint.
- Day 7: governance, auditability, rollback, or maintainability.
- Optional second-week post: AI assistance or tool comparison, only if the earlier topic gets traction.

Do not publish near-identical angles on consecutive days.

## Brand And Product Boundary

When converting product material:

- Do not turn the main post into a feature list.
- Do not hide a brand pitch inside a fake user story.
- If using a brand account or asking for official product feedback, disclose the product context clearly.
- If using an organic discussion format, discuss the problem first and keep product names out of the main post unless they are naturally part of the question.
- Product details can be added in follow-up comments only if they answer a real question and are disclosed transparently.

Key test: if all brand names are removed, the post should still read like something a Reddit user might ask.

## Quality Checklist

Before finalizing, verify:

- The title sounds like a real user question.
- The title includes a specific scenario or constraint.
- The first paragraph gives real context.
- The post mentions current tools, existing options, or realistic pain where appropriate.
- It includes 3-6 concrete requirements or questions when bullets are used.
- The ending asks for real experience.
- It avoids brand hard-sell, slogans, and perfect claims.
- The body is roughly 80-180 English words.
- It reads like a Reddit user, not a brand account.
