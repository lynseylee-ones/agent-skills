# ONES Agent Skills

Public AI agent skills for ONES.com workflows.

This repository currently includes skills for ONES App development and Reddit-native content drafting.

It is designed for teams that want AI agents to work with ONES App specifications, ONES Open Platform capabilities, practical app extension planning, and community-facing content workflows.

## Current Skills

| Skill | What it helps with | Status |
| --- | --- | --- |
| [`dev-ones-app`](./dev-ones-app) | Evaluate, design, build, and package ONES Apps based on local ONES App specifications. | Available |
| [`reddit-post-writing`](./reddit-post-writing) | Turn source material into Reddit-native English discussion posts and one-week posting plans. | Available |

## What You Can Do Today

Use `dev-ones-app` when you need an AI agent to help with ONES App development tasks, including:

- Evaluate whether a ONES App requirement is supported
- Map product requirements to ONES Open Platform capabilities
- Identify required OpenAPI, Hosted API, Events, Extensions, Web SDK, storage, manifest, or runtime capabilities
- Design implementation plans for frontend, backend, storage, permissions, and verification
- Build hosted ONES Apps with `ones create`
- Fetch local app specifications with `ones specs fetch`
- Package and validate `.opkx` deliverables with `ones build`

Use `reddit-post-writing` when you need an AI agent to help with Reddit content tasks, including:

- Turn transcripts, product notes, or research notes into Reddit-native posts
- Build a one-week posting plan around one central theme
- Create 4-5 post angles without turning the source into hidden promotion
- Draft posts for Jira, Confluence, Atlassian migration, self-hosted, on-prem, air-gapped, project management, wiki, knowledge base, or workflow automation discussions
- Decide whether a brand or product should appear in the post body, follow-up comments, or not at all

## Quick Start

1. If you do not have a ONES account, [sign up for free](https://ones.com).
2. Open the skill folder that matches your task: [`dev-ones-app`](./dev-ones-app) or [`reddit-post-writing`](./reddit-post-writing).
3. Ask your AI agent to use that skill for the task.
4. Use official ONES documentation when you need product or platform background.

## How `dev-ones-app` Works

`dev-ones-app` follows a spec-backed workflow.

Instead of relying on memory or assumptions, it uses local ONES App specifications from `.ones/ones-app-specs` to evaluate requirements, map capabilities, and guide implementation decisions.

The skill is designed to keep important capability claims traceable to local evidence, such as:

- OpenAPI specifications
- Hosted API specifications
- Event schemas
- Extension schemas
- Web SDK guides
- Manifest and runtime schemas
- ONES App development guides

## Example Prompts

You can ask an AI agent to use `dev-ones-app` with prompts such as:

- Use `dev-ones-app` to evaluate whether this ONES App requirement is supported.
- Use `dev-ones-app` to map this workflow to ONES Open Platform capabilities.
- Use `dev-ones-app` to design a hosted ONES App and package it as `.opkx`.
- Use `dev-ones-app` to check which scopes, events, extensions, or manifest fields are required.
- Use `dev-ones-app` to plan the frontend, backend, storage, and verification path for this ONES App.

You can ask an AI agent to use `reddit-post-writing` with prompts such as:

- Use `reddit-post-writing` to turn this webinar transcript into 4-5 Reddit-native posts.
- Use `reddit-post-writing` to create a one-week Reddit posting plan around Jira workflow migration.
- Use `reddit-post-writing` to rewrite these product notes as problem-led Reddit discussion posts.
- Use `reddit-post-writing` to decide whether the product should be mentioned in the main post or only in follow-up comments.

## Related ONES Capabilities

`dev-ones-app` is designed around ONES App and Open Platform capabilities, including:

- ONES Apps
- `.opkx` packaging
- ONES OpenAPI
- Hosted API
- Events
- Extensions
- Web SDK
- App manifest and runtime configuration
- Structured data storage and file storage

## About ONES

ONES.com is an enterprise-grade, AI-powered platform for project and knowledge management.

ONES Apps extend ONES.com through Open Platform capabilities such as OpenAPI, Events, Extensions, Web SDK, hosted APIs, storage, and app packaging.

## Future Skill Areas

This repository is structured to host more ONES-related AI agent skills over time.

Future skill areas may include:

- Project and work item reporting
- Wiki-based delivery summaries
- Migration planning notes
- Automation and integration recipes
- Delivery status and meeting note generation

These areas are listed as future directions and are not covered by the current skills unless explicitly described in a skill folder.

## Discussions and Feedback

Questions, feedback, and suggestions are welcome.

Use [GitHub Discussions](https://github.com/ONES-com/agent-skills/discussions) to ask about use cases, share ideas, or suggest future skill areas. If you find a specific issue with an existing skill, open an issue or pull request.

## FAQ

### What is `dev-ones-app`?

`dev-ones-app` is an AI skill for evaluating, designing, implementing, and delivering ONES Apps. It helps agents work from local ONES App specifications and produce spec-backed `.opkx` solutions.

### What is `reddit-post-writing`?

`reddit-post-writing` is an AI skill for turning source material into Reddit-native English discussion posts. It helps agents extract one central theme, create 4-5 post angles, plan a one-week rhythm, and avoid turning product-heavy source material into hidden promotion.

### What is a ONES App?

A ONES App is an extension built for ONES.com. It can use ONES platform capabilities such as OpenAPI, Events, Extensions, Web SDK, hosted APIs, storage, and manifest/runtime configuration.

### What is `.opkx`?

`.opkx` is the packaged deliverable format for ONES Apps. The `dev-ones-app` skill uses `ones build` as the default packaging and validation step.

### Can this skill help with Jira or Atlassian workflow planning?

It can help with capability mapping and app extension planning when a team wants to evaluate whether a workflow can be implemented as a ONES App. It should not be treated as an automatic Jira plugin migration tool.

### Does this skill support on-premises or air-gapped environments?

The skill focuses on ONES App development and packaging. Deployment options depend on the target ONES environment and should be verified with official ONES.com product and deployment documentation.

## Related ONES.com Resources

- Product website: [ones.com](https://ones.com)
- Documentation: [docs.ones.com](https://docs.ones.com)
