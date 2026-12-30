---
title: My AI Workflow in 2026
date: 2026-12-12
layout: post
excerpt: The principles, tools, and techniques behind my AI workflow.
---

As we finish out 2026, I wanted to write down my current AI workflow for Software Engineering projects.  It’s not unique or surprising, but I think it will be fun to look back in 6-12 months and see how much has changed.  I evolved my workflow significantly and frequently throughout the year so this will be a snapshot of where things are at the end of the year.

## Principles

The foundational principles that guide my workflow are the following:

- **Care about quality** - I may not be crafting the code anymore, but I still aim to craft a quality codebase.
- **Software fundamentals** - The fundamentals still matter.  Slop code and slop system design might work in the short term, but will cause problems in the long term.
- **Leverage my expertise** - I’m not a passenger in the process.  I use my expertise to guide the system design and develop the guardrails that lead to quality results. I continuously improve the tools and flow to produce quality results faster.
- **Align through planning** - I invest time hashing out the system design and requirements to produce docs that guide agents instead of just handing over the fate of the system to the model.  It takes time up front, but the value compounds over the life of the project.
- **Leverage the smart zone** - Agents work best when their context window stays within the smart zone (currently 0-150k tokens).  I use grilling sessions and planning iterations to break the project down into smaller chunks of work that fit well within the agent’s smart zone for higher quality results.
- **Externalize the context** - I keep the project’s context in an external system so that agents can discover it and improve it.  I avoid keeping context in local files.  Externalizing the context gives visibility to other people and agents to help with collaboration and coordination.

## Workflow

1. Align with the agent on what we are trying to build.
1. Build out a project scaffolding.
1. Break the project down into tickets with blocking relationships.  Prefer vertical slices when possible.
1. Group the tickets into milestones.
1. Work each ticket.
1. At the end of a ticket, update artifacts and relevant tickets that remain.
1. Periodically update the project status.

Project Components

- **Project Overview** - High-level description of what done looks like and why it’s valuable.  Pointers to relevant documents.  In Linear, I create a Project and use the description field for this.  I attach documents to the project for the Design Doc and Ledger (below).
- **Status Page** - A human friendly visual overview of the project’s status.  Includes the high-level goal, high-level system design (ideally with diagrams), milestones with progress indicators, key decisions and changes.  Pointers to more detail.
- **Design Doc** - A detailed description of what we are building that includes decisions along the way and pointers to research and prototypes for reference.
- **Ledger** - A collection of derived facts so that each agent doesn’t waste time/tokens re-deriving the same information.  Examples include stuff like which repos are involved, benchmarking results, results from inventorying related datasets, etc.
- **Tickets** - Individual work items scoped to fit in the agent’s smart zone.  The description contains the essential context the agent needs for that task with pointers to other documents if more information is needed during the task.  Comments record key updates before (e.g. changes in requirements or design), during, and after (e.g. design changes after completion) the task.  The ticket title and description may be updated several times during the project as the design evolves.  Tickets define blocking relationships so that agent’s can determine which tickets are a viable to start next.
- **Skills** - Agent skills I use to manage the project and drive the work.  More below.

### Skills

- Matt Pocock’s `/grill-with-docs` and `/wayfinder` for driving sessions to align on requirements and system design.
- `/work-ticket` my personal skill I use to work an individual ticket.
  - It puts the ticket in progress and assigns it to me.
  - Loads context from the ticket’s description and relevant project pointers.
  - Loads relevant info from the ledger to avoid re-deriving information.
  - Starts the work.
  - When done, I say “close out” and it does the following:
  -   Posts summary of the work to the ticket.
  -   Updates and/or comments on relevant open tickets so they have the latest info.
  -   If needed, offers to open up new tickets for any additional work discovered during the task.
  -   Closes the ticket.
- `/status-update` Creates/updates a human-friendly html page with the following:
  - High-level project description and completion percentage.
  - Brief summary of the project’s current state.
  - High-level system design, ideally with diagrams.
  - Milestone list with progress indicator for each milestone (ready, in-progress, done, etc).
  - List of key decisions and changes during the project.
  - Pointers to other project documents for more detail.

## Notes

- Sadly, I don’t write any code by hand any more.  I very occasionally look at code in my editor (Zed), but generally spend all my time in the Claude Code CLI.
- I use Claude Opus on medium effort for most tasks and Sonnet for subagents.  I occasionally use Fable for difficult/complex tasks, but Opus is usually sufficient.
- I’ve experimented with parallel execution a bit, but most of my project work is sequential.
- I’ve shipped features for several projects with this workflow, but not an entire project yet end-to-end.  The workflow keeps changing/evolving!
