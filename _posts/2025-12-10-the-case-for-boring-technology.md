---
layout: post
title: "The Case for Boring Technology"
date: 2025-12-10
author: Marcus Obi
category: Engineering
excerpt: The most reliable products we've shipped were built on the most unexciting stacks. There's a reason for that.
---

Every few months, a new framework or runtime promises to change everything. And sometimes they do — eventually. But for most product teams, chasing the new thing is a reliable way to accumulate pain.

This isn't a contrarian take. It's a pattern I've watched repeat itself dozens of times.

## What "boring" actually means

Boring technology isn't bad technology. It means:

- The docs are thorough and battle-tested
- The error messages have been Googled a thousand times (and solved)
- The ecosystem has had time to mature — plugins, libraries, ORMs, auth solutions
- You can hire for it

When we chose Ruby on Rails for a client's fintech MVP last year, a few people raised eyebrows. Rails is 20 years old. But we shipped in eight weeks, the team of two managed it without a devops hire, and the codebase is still clean and fast 18 months later.

## The cost of novelty

New technology has a hidden tax. You pay it in:

- Documentation that doesn't exist yet (or exists only as GitHub issues)
- Stack Overflow answers that reference an older API
- Libraries that haven't been updated in six months
- Hiring — it's hard to find people who know something that's 18 months old
- Your own time, spent understanding the framework instead of building your product

This tax is sometimes worth paying — especially if the technology genuinely solves a problem that existing tools can't. But the bar should be high.

## The hype cycle trap

Most developer tooling follows a predictable pattern: launch with excitement, early adopters hit sharp edges, rough edges get smoothed out over 18–24 months, the technology becomes reliable and boring.

If you adopt at launch, you absorb all the early-adopter pain. If you adopt at "boring," you get a tool that works well with a fraction of the risk.

Waiting isn't always the right call. But understanding where in the hype cycle a technology sits is a useful frame.

## When new technology is worth it

There are real cases where reaching for something newer is the right call:

- The performance characteristics of existing tools genuinely can't meet your requirements
- You're building infrastructure (not just a product) and the choice has 10-year implications
- Your team has deep expertise in the new thing — the learning cost is already paid

But "it's exciting" and "other people are using it" are not in this list.

## A concrete heuristic

Before adopting a new tool, I ask: can I find three people who have run this in production for more than a year and written about it? If I can't, I wait. That filter has saved us from a lot of pain.

The unglamorous truth: the most reliable products we've shipped ran on Rails, Postgres, and a $50/month server. The complexity was in the product, where it belonged — not in the infrastructure.
