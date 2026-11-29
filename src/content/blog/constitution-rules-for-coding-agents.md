---
draft: true
title: "Stop Repeating Yourself to Your AI: Writing a Constitution for Coding Agents"
snippet: "Why I put my engineering standards into RFCs that coding agents and code reviewers can look up, instead of pasting the same reminders into context over and over."
image:
  {
    src: "https://images.unsplash.com/photo-1593720213428-28a5b9e94613?&fit=crop&w=430&h=240",
    alt: "TODO: replace placeholder image",
  }
publishDate: "2026-11-28 12:00"
category: "Engineering"
author: "Gary Varner"
tags: [ai, agents, code-review, engineering-standards]
---

<!--
DRAFT. Open questions are marked with "> **TODO**" blocks. Remove them before setting draft: false.
Tracking issue: see GitHub issue "Blog post: Constitution".
-->

### Telling my agent the same thing over and over

It started with `useEffect`. One day I kept telling my coding agent not to use it. I even kept pasting the "You Might Not Need an Effect" post into its context, and it still reached for `useEffect` every time.

That same day I read Cloudflare's post [How Cloudflare enforces engineering standards using AI](https://blog.cloudflare.com/engineering-standards-enforcement). It describes the Cloudflare Codex: engineering standards written as RFCs, with their `MUST` and `SHOULD` statements extracted into structured JSON so AI reviewers can check work against them without loading every RFC into context. Over about four months, their AI code reviewer flagged nearly 230,000 violations.

That's when it clicked. I shouldn't have to repeat myself. If the rule were written down as a well-written RFC that the agent could look up, the agent could check it for itself. I didn't have Cloudflare's scale, but I had the same problem, so I built a small version of the idea for myself.

Until then, my standards lived only in my head and in blog posts. Neither is something an agent can reliably find, and neither works for a whole team.

This post is for anyone who wants to make AI better at writing and reviewing code.

### What Constitution is

[Constitution](https://github.com/ghosty-labz/constitution) is a central repo of rules that keeps AI in check for a whole team.

**Why RFCs?** I went with a standard people already know. There are plenty of examples on the web, so nobody has to learn a new format to write a rule.

**Why only `MUST` and `SHOULD`?** Each RFC's requirements are extracted into JSON. Sending only those statements keeps the context small, and most of the time that's all an agent needs to correct itself.

**Why two layers?** Writing an RFC is a human practice. The JSON is for agents. When an agent needs the full reasoning, it can still fetch the whole RFC.

| Path | Who it's for |
| --- | --- |
| `rfcs/NNNN-name.md` | People write the standards here. |
| `constitution/NNNN-name.json` | Agents read the `MUST` and `SHOULD` statements from one RFC. |
| `constitution/index.json` | One line per RFC, so agents can find rules without loading every payload. |

### How it works

> **TODO (question 8):** Walk through one real RFC from draft to merge, its payload, and how an agent uses it. Is there a real `useEffect` RFC to use as the running example, or should we write a sample one?

The workflow:

1. Copy `templates/rfc.md` to `rfcs/NNNN-name.md` and write the standard.
2. Set `status: approved` and open a pull request with just the RFC.
3. An agent extracts the payload and updates the index on the branch.
4. Merge. The rule is approved once it's on `main`.

> **TODO (question 9):** Why the strict format rules (one keyword per sentence, requirements only under `Proposal`, every sentence ends with a period)? Did any of them come from something going wrong?

> **TODO (question 10):** Why does `check` *prove* each extraction (exact sentences, sha256, stable slugs) instead of trusting the agent? What breaks if a payload drifts from its RFC?

> **TODO (question 11):** Why is `index.json` separate from the payloads? Is it about context-window cost?

> **TODO (question 12):** What do domains and owners do, and who decides what goes into a domain?

### The agents

> **TODO (question 13):** How does an agent use the Constitution during code review? During coding?

> **TODO (question 14):** When do you use the extraction agent on pull requests, and when the `extract-rfc` skill by hand?

> **TODO (question 15):** `check` can't verify whether a reworded statement kept the right slug. How do you handle that judgment call?

### What I've learned

> **TODO (question 16):** What changed once you started using it? Examples of faster reviews, ended arguments, or better agent behavior.

> **TODO (question 17):** What did you try first that didn't work?

> **TODO (question 18):** Anything surprising about writing standards that both people and machines have to read?

### What's next

> **TODO (question 19):** What will promotion to `enforced` look like, and what changes once a rule is enforced?

> **TODO (question 20):** Internal only, or do you want others to adopt the pattern or fork the repo?

> **TODO (question 21):** What should a reader do after finishing the post?

<!--
Framing decisions still open:
- Tone: build log, opinion piece, or tutorial?
- Visuals: a diagram of the RFC → JSON → agent flow? An RFC next to its payload?
- Header image: replace the placeholder above.
-->
