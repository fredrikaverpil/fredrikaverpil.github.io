---
title: "Entering 2027 with LLM-assisted coding"
date: 2027-01-01
draft: false
tags: ["llm", "claude", "google", "antigravity", "mistral"]
categories: []
---

It is Jan 1st and time to do some reflection on the past year. Because of LLMs,
a lot has changed. These are my personal views on the topic of LLM-assisted
coding.

## Human-in-the-loop (HITL) and staying accountable

A lot of what Redowan is writing in
[Atelier, not software factory](https://rednafi.com/ai/atelier-not-factory/)
resonates with how I reason about working with LLMs and how I approach
LLM-assisted software engineering in general. I don't believe in the hype around
"software factories" as a long-term way to do responsible software engineering
where you take accountability for your work.

This might come across as extreme to some, but I rarely write my own code
anymore and in _some_ cases I just skim over the written code, to see it was
written in a way that fits my expectations. That only works because I steer the
agent using elaborate skill-based workflows, instructions and clear requirements
along with methods to verify or test the implementation, often one step at a
time. The workflows have been built over time from personal experience and
company or peer expectations, while I ground the direction itself in
architectural reasoning, RFCs, ADRs, security, ethics, deep product
understanding and a sense of priorities.

Don't get me wrong, the LLM knows more than me, but it doesn't always know how
its knowledge should be _applied_. That's my job.

LLMs have without a doubt made me 5-10x more efficient as a software engineer.
I'm practically never "stuck" anymore, like back in the day when resorting to
Stack Overflow and help from others. But one thing I have a very hard time
letting go of is staying in the loop, continuously partaking in the chat session
with the agent. I don't attribute git commits to the agent as I view myself as
accountable.

### Burnout and brain fog

Because of how I want to stay in the loop, taking ownership and being able to
explain what the code I help produce actually does, I cannot stay efficient
while focused if I context switch too much (just like in the old days,
pre-LLMs). For me, it is enough that I get interrupted ad-hoc by colleagues or
meetings at work to make it take some time to get back into the flow.

Running multiple LLM chat sessions is like a multiplier to this context
switching problem. I could have probably dealt better with this as a "young
gun", but my brain gets completely fried by this kind of multitasking and I
think it does real harm to you. It is no fun to come home to your family after
work and feel like your brain just wants to check out and go to sleep.

I consciously strive towards
"[stop starting and start finishing](https://www.youtube.com/watch?v=7xt94qAcSp8)",
whenever possible. I _want_ to limit the context switching to a minimum for both
myself and my colleagues.

Despite this deliberate "slowdown" of what could have been with an agent swarm,
I often feel very good about me and my colleagues understanding what we are
shipping and the decisions made along the way.

### Loop engineering

I work with the agent to record what I want to do, laundry-list style, in a
markdown plan. References, links to relevant code and docs are added. I then
have the agent work in iterations on this plan, step by step, with me in the
loop, until the plan is completed. Key elements of each step includes writing
testable/verifyable code and
"[self review](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/skills/self-review/SKILL.md)"
as well as asking other models for a
"[second opinion](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/skills/second-opinion/SKILL.md)".

I use a skill I've called
[plan-loop](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/skills/plan-loop/SKILL.md)
to manage my loop engineering.

#### Limiting the slop cannon

I've done enough work with LLMs to see they reasonably do not know when to stop
when not given a clear scope. If you ask them for a code review repeatedly, they
keep finding new edge cases and nits. Sometimes they introduce massive
maintenance burden and code that is completely unnecessary or _should_ remain
undefined for the time being.

Even if you give the LLM very clear instructions, scope and
requirements, unknowns might come up mid-implementation, which throws the agent
off into seemingly strange side quests and where it might want to take
"executive decisions" itself. I would not want to give instructions to the LLM
on how to treat this "back and forth" up-front and then expect it to finish its
work and meet my expectations without any interaction along the way. I always
instruct the LLMs with "interview me with any open questions", which I have
considered to become golden words for LLM-assisted work. I _want_ the agent to
stop and ask me things when it encounters an unclear fork in the road as much as
I want colleagues to do the same.

#### Staying smart

I limit each step of the plan (each iteration of the loop) to around 200k tokens
(or ~20% of a 1M context window), most often completing a step in each
iteration, using the "plan-loop" skill. This seems to keep the LLM aware of the
big picture but more focused on the task at hand and very good at raising
questions and discussing approaches before starting the work for the given
iteration.

I think I get better quality out of the model this way in comparison to relying
on context compaction (where I have no control over what the LLM decides to pass
on to the next session). Especially since I have the agent edit and add to the
markdown plan when milestones are reached or important findings are made which
could potentially also change the overall plan.

#### Hitting the prompt cache

Keeping each step in the plan small (and below 200k tokens), keeping my
markdown plan up to date and staying focused in one chat session increases the
chance I have of hitting the prompt cache. Cache hits come with a massive 90–95%
discount on input tokens, while a cache miss not only loses that discount. It
often carries a ~25% cache-write surcharge on top of base input pricing to
re-cache the whole conversation prefix. Depending on your model vendor, license
or setup, the prompt cache might only live for 5 minutes or up to an hour.

The idea is that I can come back after a meeting, after lunch or the next
morning without paying to re-process a huge cold session. Instead, I can just
hit `/clear` and run `/plan-loop let's continue with feature x`. This has saved
me a lot of usage quota (and real money on API usage) and has given me a lot of
value back from the $20/mo Claude/Gemini subscriptions. My
[custom statusline for Claude Code](https://github.com/fredrikaverpil/claudeline)
also warns me about this, so I get a headsup. I'm planning on implementing
something similar for
[my custom statusline for Antigravity](https://github.com/fredrikaverpil/agyline).

Note that the harnesses don't know out of the box when the context of the
session hits 200k tokens, but you can build plugins to make them aware. Mine can
be found in [my dotfiles repo](https://github.com/fredrikaverpil/dotfiles).

### Worries on removing the HITL (ranting)

I guess I learnt coding the hard way (for my generation), as I'm mostly
self-taught. Moving between languages with curiosity and a sense of
stubbornness, making the code do what I wanted it to do. Hitting walls and,
through trial and error, reaching acceptable goals, realizing what I think is
elegant vs bad form. Having no shortcuts available to me. Considering
programming an artisanal craft, if you will, and not viewing it as a black box
of magic. I wonder how the next generation will look at software engineering and
I worry they will not find joy or attraction to the profession of software
engineer if they are reduced to a "meat proxy".

I am not sure what to make of
[Recursive Self Improvement](https://en.wikipedia.org/wiki/Recursive_self-improvement).
It makes sense to have a healthy and iterative feedback loop in software
engineering, just in general. But I can see a problem with letting the LLM
self-improve to the extent where we humans no longer understand what it did or
why during that process. As long as LLMs are considered a tool and not a
replacement for human accountability, we are going to make it. But the moment
LLMs are no longer viewed only as tools, I think we will have a problem.

There will always be critical problems to solve around upholding safety, ethics
and society itself. Can such code be implemented safely and ethically by an LLM,
without a human in the loop, as long as it has \[insert assurance here\] in
place?

### Prototyping does not require HITL

I believe in going nuts with LLMs when it comes to prototyping or validating an
idea. Just ask the agent to run with it and see where it takes you. But that's
not the same methodology to use when aiming towards shipping something concrete
to prod.

As long as your prototype can also be used "for real", provide value without
risking severe negative impact (personal work, internal tools, low-stakes
projects), why not?

## Determinism before probabilism

Plain and simple, the more the LLM can execute a program to conduct its work,
the better. You will get consistent executions and comparable results instead of
having LLMs coming to different conclusions given the same input.

## The review bottleneck and classification of work

The bottleneck has moved from _writing_ the code to _reading_ and _reviewing_
the code. I'm open to experimenting with classification of work which could
steer the required level of review and potentially offload a lot of human
attention from this bottleneck. This is a very complex topic but I'm excited to
explore this during the coming year.

For example, you could argue that an LLM can nowadays do a better job than
humans at determining how safe it is to merge a dependency update, as it can
very quickly go over all code changes in addition to reading related discussions
and the release notes/changelog (like with
[this skill](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/skills/dependabot-review/SKILL.md)).
Perhaps all you as a human reviewer would do is read the report. The big
question is what it takes for an agent to read this report and assess whether
the update can be shipped without pinging a human about it first.

Another example of classification could be on-call or incident management where
you often struggle with signal vs noise. If an incident can confidently be
deemed as noise, I think that could be great.

As with anything else, great care has to be taken here as some level of
accountability still needs to be assigned to a human in this process, in my
opinion.

## Anthropic -> Google -> Mistral?

I have been using Claude Code daily ever since Opus 4.5 blew minds all over the
world during the 2025-2026 holidays. But I do not feel that Anthropic aligns
with my ideals very much any more. They leverage
[thousands of agents](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/),
[merging thousands of PRs a day](https://www.anthropic.com/research/redesigning-source-control).
I have a very hard time believing they know exactly what they ship,
[where my data really goes](https://news.ycombinator.com/item?id=51134890) or
what their own impression of accountability is like.
An employee also recently made
[scary statements](https://news.ycombinator.com/item?id=51079241)
about allowing Claude to kill in some circumstances.

As a European, [Mistral models](https://docs.mistral.ai/models) are very
interesting of course, due to how Mistral is very much into open weights, local
models and respects EU privacy laws. But their models (or harness) are just not
on par with the frontier models yet. I have therefore looked towards
Google, who have always been in the back of my mind as "cooking" and I have just
been waiting for them to pick up speed.

Lo and behold, it looks like not only their models (specifically Gemini 4 Neon)
but also their Antigravity CLI harness is in really good shape. I have basically
replaced Anthropic's offering with Google's for my own personal use and I really
like it. I
[pointed](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.gemini/config/skills.json)
the Antigravity CLI to
[my existing skills](https://github.com/fredrikaverpil/dotfiles/tree/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/skills)
and symlinked
[`~/.claude/CLAUDE.md`](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/CLAUDE.md)
to `~/.gemini/GEMINI.md` with just a few tiny modifications. Their CLI is
extremely similar to how Claude Code works and most slash commands are
identical.

Despite Google being Google, they have a different methodology than Anthropic.
In short, Anthropic is treating its own organization as an aggressive live
experiment in autonomous software delivery, whereas Google anchors its workflows
more around human engineering ownership and explicit approval gates. In
particular, Google's internal engineering culture still has strict
human-ownership requirements. When Sundar Pichai
[announced at Cloud Next (April 2026)](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/)
that 75% of new code at Google is AI-generated, he explicitly qualified it as
reviewed and approved by human engineers. Google isn't avoiding agent swarms,
but the difference is more about institutional guardrails and legacy review
gates (enforced human CL ownership at a massive, older company) versus
Anthropic's willingness to push closed-loop agent-authored/agent-reviewed merges
aggressively as a younger organization.

The Go team at Google, the primary stewards of the Go programming language,
[announced very mature expectations for contributors](https://go.dev/blog/llm-era)
as late as December 2026. Here they expect the author to be able to "explain
every line of code changed or discuss an issue commented on in detail".

Mistral does not seem to have published anything public about their internal
code-review process or engineering guardrails (unlike Anthropic's post on
redesigning source control, or Google's Cloud Next disclosures). I look forward
to understanding better how they conduct their business as well as seeing more
powerful models coming out from them during 2027.

## Closing comments

We are clearly past LLMs being "just a word completion engine". In 2027 we will
likely see more reckless actors taking the human out of the loop entirely in
favor of massive impact. It is a competitive race in their minds and a way to
stay relevant. I just hope HITL doesn't become a controversial stance this year.

I am very bullish on Google in general (being a Go backend engineer and all).
Even more so now, and I'm hopeful for the future with them and their LLM
offerings. And for Mistral, I hope they will find their segment to shine in;
perhaps in local, private compute - even on modest hardware.

Encryption seems to become an important topic this year. Don't forget to prime
your `AGENTS.md`, `GEMINI.md` or `CLAUDE.md` (example
[here](https://github.com/fredrikaverpil/dotfiles/blob/c0becc2797547f3b0d20b97b7b3d700cfc8d77c3/stow/shared/.claude/CLAUDE.md?plain=1#L168-L210)).
