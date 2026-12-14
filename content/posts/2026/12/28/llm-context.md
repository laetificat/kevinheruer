+++
title = "LLM Context"
date = "2026-12-28T10:02:09+01:00"
author = "Kevin"
cover = ""
tags = ["ai", "context", "llm"]
keywords = ["ai", "context", "llm"]
description = "Creating a bullet proof context environment for your agents"
showFullContent = false
+++
# Triple-layer context structure for AI-agents

The idea is that your context exists in three layers:

- Memory
- Wiki
- Skills

## The When

The memory is what your agent builds automatically (mostly), the most basic version is the current chat but most providers added a local file based long(er) term memory.
You can also expand on this system by using services like Mnemosyne or Honcho.
The memory keeps track of when things happened and usually has a short summary form. It tells the agent when something happened.

## The Why

The Wiki is where your agent actively works in, it doesn't happen automatically and needs intent to add or update the wiki.
Famously the [LLM Wiki pattern by Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) has kicked this off.
The Wiki keeps the details, the research it took to get there and the outcome in a structured pattern. This is the why.

## The How

Then there are the skills, these have been around for a while now. Skills describe a workflow, pattern, or a repeatable action.
It tells the agent how to do something consistently.

So together we have the `When`, `Why`, and `How`.
With these three pillars agents can autonomously work in the background and improve over time.
