---
layout: post
title: "Shipping Faster Without Cutting Corners"
date: 2026-01-22
author: Marcus Obi
category: Engineering
excerpt: Speed and quality are usually framed as a tradeoff. In our experience, they don't have to be — if you're disciplined about what you defer and what you don't.
---

There's a persistent myth in software development that shipping fast means shipping sloppy. Corners get cut. Tests go unwritten. Tech debt accumulates. Eventually, velocity grinds to a halt and you're paying back everything you borrowed.

We've shipped dozens of products at Meridian. Here's what we've learned about moving quickly without making a mess.

## Define "done" before you start

Scope creep is the number one killer of shipping velocity — not technical difficulty. The best way to ship fast is to get ruthlessly clear about what version 1 actually is before anyone writes any code.

We run a short scoping session at the start of every project with one agenda item: what is the smallest version of this thing that is genuinely useful to a real user? Everything else goes into a backlog. You can always ship v1.1 next week.

## Tests aren't the enemy of speed

A common false economy: skip the tests to ship faster. This works for exactly one iteration. After that, every change becomes slower because you're afraid to break things. Manual QA takes longer with every release. A bug in production costs ten times as much to fix as one caught in CI.

Our rule: write tests for anything that would be embarrassing to break in production. That's usually not everything — it's the core happy paths and the payment flow.

## The 80/20 of performance optimization

Don't optimize prematurely. But do take 20% of the time you'd otherwise spend on premature optimization and apply it to:

- Correct database indexes from the start
- N+1 query detection in your ORM
- Lazy loading images and heavy assets

These are cheap to get right initially and extremely painful to retrofit later.

## Batch your decisions, not your work

One of the biggest time sinks in any project is decision-making latency. You write code, you need a design decision, you wait two days, you come back, you've lost context.

We batch design decisions into weekly reviews, not ad-hoc Slack threads. Everything that's blocking engineering gets resolved in one 45-minute session. This keeps engineers in flow and keeps decisions from stacking up.

## What to defer (and what not to)

Some things are genuinely safe to defer:

- Internationalization (unless you're launching in multiple markets)
- Advanced analytics and custom dashboards
- Admin tooling and internal dashboards
- SEO optimization beyond the basics

Some things that look deferrable but aren't:

- **Authentication and authorization.** Retrofitting a permissions model is brutal.
- **Data schema decisions.** Migrations are painful. Think ahead.
- **Accessibility.** Retrofitting ARIA and keyboard nav is far harder than building it in from the start.

The pattern: defer things that live at the edges of the system. Don't defer things that are woven through the core.

## Ship often, not just fast

Ultimately, the teams that ship most reliably aren't the ones who work the hardest in sprint — they're the ones who've built a culture of small, frequent releases. Each release is low-stakes. The deployment muscles are well-exercised. The team isn't afraid of the deploy button.

Optimize for deployment frequency, and raw speed tends to follow.
