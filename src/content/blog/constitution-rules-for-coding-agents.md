---
draft: true
title: "Stop Repeating Yourself to Your AI: Writing a Constitution for Coding Agents"
snippet: "Why I put my engineering standards into RFCs that coding agents and code reviewers can look up, instead of pasting the same reminders into context over and over."
image:
  {
    src: "/blog/constitution-header.jpg",
    alt: "Robots in powdered wigs and colonial coats signing a parchment constitution with quill pens",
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

The best way to show it is the rule that started all this: [RFC 0002, Reduce Use of useEffect](https://github.com/ghosty-labz/constitution/blob/main/rfcs/0002-reduce-use-effect.md).

**1. A person writes the RFC.** It starts from `templates/rfc.md` and reads like any RFC. It has a Summary, a Motivation explaining what goes wrong with unnecessary Effects, and a Proposal with the rules themselves. The rules are drawn from the React team's "You Might Not Need an Effect," the same post I kept pasting into context:

```markdown
### When to use an Effect

- An Effect MUST be used only to synchronize a component with an external
  system, such as the browser DOM, a network connection, a timer, or a
  non-React widget.
- Code that runs because of a specific user interaction MUST live in the
  event handler for that interaction rather than in an Effect.
```

**2. An agent extracts the requirements.** When the pull request is opened, the extraction agent pushes `constitution/0002-reduce-use-effect.json` to the branch. Each `MUST` and `SHOULD` sentence becomes a statement with a stable slug and a link back to its section of the RFC:

```json
{
  "slug": "effects-only-synchronize-with-external-systems",
  "section": ["Proposal", "When to use an Effect"],
  "level": "MUST",
  "text": "An Effect MUST be used only to synchronize a component with an external system, such as the browser DOM, a network connection, a timer, or a non-React widget.",
  "href": "/rfcs/0002-reduce-use-effect/#when-to-use-an-effect"
}
```

**3. Merging approves it.** Once the pull request is merged, the RFC's status flips to approved.

**4. Agents look the rules up.** An MCP server makes it easy to browse the rules. An agent can start from `index.json`, load just the payload it needs, and follow `href` back to the full RFC when it wants the reasoning.

> **TODO:** I'm still writing the skill that tells agents how to use the Constitution. Once it exists, describe how it fits with the MCP server, and add a link to the MCP server if it's public.

#### Strict rules, exact extraction

The RFC format is strict on purpose. Every sentence with a requirement keyword has exactly one `MUST` or `SHOULD`, sits under `Proposal`, and ends with a period. A linter checks this on every pull request.

Those rules keep extraction exact. Each sentence becomes one statement with one level, so there's never a question of where a rule starts and ends or how strong it is. Because the extraction is exact, agents can trust it.

#### Proving the extraction

An agent writes the JSON, but I don't take its word for it. Before anything is pushed, `check` proves the payload against the RFC:

- Every statement's text is a sentence copied word for word from the RFC.
- Every requirement keyword in the RFC is covered by exactly one statement.
- The payload stores a sha256 hash of the RFC, so editing an RFC makes the check fail until it's extracted again.
- Slugs are unique, and none can disappear.

The hash is there so agents never enforce a stale rule. If someone changes an RFC, the old payload can't sit around pretending to be current.

The slugs are there so a rule can be referenced. `effects-only-synchronize-with-external-systems` means the same thing today as it will a year from now, so anything that points at it keeps working.

The one thing `check` can't prove is whether a reworded statement kept the right slug. More on that below.

#### Finding the right rules

Loading every payload into an agent's context would undo the point of extracting just the requirements. So the Constitution also has `index.json`, with one line per RFC. The MCP server reads the index, so an agent can see which rules exist and load only the payloads that apply to what it's working on. The index keeps context low.

#### Domains and owners

Every RFC belongs to a domain, and every domain has an owner who approves the RFCs in it. Right now there are three: `constitution` for rules about the Constitution itself, `control-plane` for control plane services, and `frontend` for browser-side code like the `useEffect` RFC. I own all three for now. As the team grows, other people will take over domains, so the person approving a rule is the person who knows that area best.

### The agents

The Constitution is meant to be used at two points.

**Before coding.** An agent checks the rules before it writes code. If it's about to touch a React component, it looks up the `frontend` rules first and starts out knowing that an Effect is only for synchronizing with an external system. That's the reminder I used to type by hand, except now the agent goes and gets it.

**In code review.** A review agent checks the pull request against the rules. When it finds a problem, it cites the slug, such as `effects-only-synchronize-with-external-systems`. The author can follow the slug back to the exact rule and the reasoning behind it, so the comment isn't just one agent's opinion.

#### Two ways to extract

Extraction happens in one of two ways. While I'm writing an RFC, I run the `extract-rfc` skill locally with a coding agent to see what the payload will look like before I open a pull request. Once the pull request is open, the extraction agent takes over and pushes the payload and index to the branch. Both use the same rules, so a payload that passes locally passes on the pull request too.

#### The one call a person makes

Software can check almost everything about an extraction, but not whether a reworded rule should keep its old slug. A typo fix should keep it. A rule that now means something different should get a new one, or everything that cites the old slug ends up pointing at a rule nobody wrote.

So the extraction agent picks the slug, and I confirm it when I review the pull request. The agent does the tedious part, and a person makes the one decision that needs judgment.

### What I've learned

Constitution is still being tested, so I don't have before-and-after results yet. I'll share them in a follow-up post.

Before Constitution, the only thing I tried was pasting "You Might Not Need an Effect" into the agent's context. It didn't stick. I had to keep reminding the agent and keep pasting the post, and every time, a whole article went into context to deliver a handful of rules. Constitution fixes both problems: the rules are written down once, and the agent loads only the sentences it needs.
### What's next

The next big step is enforcement. Right now an RFC is either a draft or approved. I'm adding a third status, `enforced`, that works the same way as in Cloudflare's Codex:

- **Approved** rules warn. A review agent points out the problem and cites the slug, but the merge isn't blocked.
- **Enforced** rules block. If a change breaks a `MUST` from an enforced RFC, it can't be merged.

Promotion to enforced is its own step, so a rule can prove itself with warnings before it starts blocking anyone's work.

For now, Constitution is just for me while I test it and build out the skill. I do plan to share it once it's ready.

Next up is the skill that teaches agents how to use the Constitution, and then the real test: does my agent finally stop reaching for `useEffect`? Follow along, and I'll share the results in the next post.

<!--
Framing decisions still open:
- Tone: build log, opinion piece, or tutorial?
- Visuals: a diagram of the RFC → JSON → agent flow? An RFC next to its payload?
- Header image: replace the placeholder above.
-->
