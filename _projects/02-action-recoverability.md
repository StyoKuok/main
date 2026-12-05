---
layout: page
title: Search, Probe, or Commit? Action Recoverability in Stateful Tool Agents
description: Evidence timing, candidate retention, and plan repair before a tool-using agent commits.
importance: 2.5
category: modeling
img: assets/img/projects/action-recoverability-teaser.png
permalink: /projects/action-recoverability/
---

[**Project page**](https://styokuok.github.io/action-recoverability/)

<a href="https://styokuok.github.io/action-recoverability/"><img src="{{ '/assets/img/projects/action-recoverability-teaser.png' | relative_url }}" alt="Three questions for a tool agent: is a successful action retained, can evidence distinguish it, and is another intervention worth its cost?" style="width:100%;height:auto"></a>

## Overview

A tool can reveal what an agent should do after its current plan has already ruled out that action. Two alarms may share a label, for example: learning their repeat schedules identifies the weekday alarm, but the agent still needs a way to recover its ID if it has already discarded it.

This project studies **action recoverability**: whether a successful execution remains reachable from a partial plan under the permitted interventions and remaining budget. Paired replays match the initial environment state and final evidence while changing when the evidence arrives and what the plan can still express.

## What the experiments distinguish

- **Candidate retention:** keeping more of an existing proposal bank can recover an omitted action, provided that bank contains a successful option.
- **Deferred binding:** an open parameter can incorporate a value learned later, while retaining more stale concrete proposals may leave the missing value unresolved.
- **Re-proposal and plan repair:** a new proposal can introduce an absent action; editing the tool sequence can restore a required dependency, such as attaching a file before sending a draft.
- **Budgeted intervention:** fixed rules and a learned continuation-value controller receive the same operations and resource limits, exposing differences in completion, incorrect commits, abstention, and model calls.

<a href="https://styokuok.github.io/action-recoverability/#method"><img src="{{ '/assets/img/projects/action-recoverability-method.png' | relative_url }}" alt="A controller chooses feasible interventions from visible state and remaining budget; restored snapshots and native evaluations supply offline continuation-value targets" style="width:100%;height:auto"></a>

## Evidence

AppWorld provides the principal paired executions, with targeted checks in ToolSandbox and τ²-bench. Across five fixed AppWorld candidate banks containing a passing action, evidence-informed pruning completes 160 of 160 paired orderings at width one, compared with 31 when pruning precedes the evidence. Keeping the full bank closes that gap. These controlled contrasts diagnose recovery mechanisms; the controller comparisons are conditional on the captured proposals, task adapters, and common selector.

The project homepage includes an interactive example, the method, and the experimental results.

[Explore the project](https://styokuok.github.io/action-recoverability/)
