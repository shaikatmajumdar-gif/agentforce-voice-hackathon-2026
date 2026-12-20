# TMT Builder - AF Voice Hackthon 2026 • CONCEPT • Why Voice Matters

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/01-why-voice-matters)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

> [!IMPORTANT]
>
> 💡 Concept — react and discuss — 3 of 3 done
>

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md)

---
---

[↩️ Back **0️⃣ BEFORE WE BEGIN • Start Here**](../000_Start-Here/README.md) · [↪️ Next **2️⃣ CONCEPT • How Voice Actually Works**](../002_How-Voice-Actually-Works/README.md)

---
---

> [!IMPORTANT]
>
> BY THE END OF THIS SECTION
>
> You'll be able to explain, to a customer, **why a voice agent is not a chat agent with a microphone bolted on** — and why the hard part isn't the AI, it's the half-second.
>

## 📋 Table of Contents

- [The oldest interface is suddenly the newest](#the-oldest-interface-is-suddenly-the-newest)
- [🎚 Feel the half-second for yourself](#-feel-the-half-second-for-yourself)
- [Voice ≠ chat: the same answer, rebuilt](#voice--chat-the-same-answer-rebuilt)
- [Why a business actually wants this](#why-a-business-actually-wants-this)
- [📞 Hear one right now (optional)](#-hear-one-right-now-optional)
- [Where we're headed](#where-were-headed)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## The oldest interface is suddenly the newest

People have been talking to solve problems for a hundred thousand years. Typing at a computer to solve them is about fifty years old. Yet almost every AI agent we've shipped so far expects you to *type.* Voice flips that back: no app to download, no login, no screen — you pick up a phone and talk, exactly like you already know how to.

That's the promise. The reason it's *hard* — and why this workshop exists — is that a phone call is the most unforgiving interface there is. On a webpage, a half-second of lag is invisible. On a call, it's the difference between a conversation and a person saying *"…hello? are you still there?"*

---

## 🎚 Feel the half-second for yourself

Drag the slider to set how long the agent waits before it starts talking back. Watch what happens to the caller. This one number — **Time To First Audio** — is the metric the entire product is engineered around.

![Feel The_half_second_yourself](./assets/000_FEEL_THE_HALF_SECOND_YOURSELF.gif)

> [!IMPORTANT]
>
> THE RULE YOU JUST FELT
>
> Callers expect a reply as fast as a human would give one — under a second. Past about 1.5–2 seconds they assume the line is dead and start talking over the agent, which breaks everything. Agentforce Voice targets sub-second first audio, and a single extra 300ms of work in the pipeline can blow that budget. Section 2 shows you exactly where those milliseconds go.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Voice ≠ chat: the same answer, rebuilt

This is the single most important idea in the whole session. A chat answer and a voice answer contain the same facts, but almost nothing else about them is the same. Here's a real answer from our Slack-install agent, as chat would render it — and as it must sound out loud.

![As Chat Renders It - As It Must Sound](./assets/001_AS_CHAT_RENDERS_IT-AS_IT_MUST_SOUND.png)

| 💬 In chat you can… | 📞 On a call you must instead… |
| --- | --- |
| 🔗 **Paste a clickable link** | 🗣️ **Say a URL out loud** so it can be typed — "slack dot com slash downloads", never `https://` |
| 📋 **Show a numbered list all at once** | ⏸️ **Deliver one step at a time** and wait for "done" before the next |
| 👀 **Rely on the reader to re-read** | 🎯 **Be understood the first time** — there's no scrollback on a phone call |
| 📁 **Write `.dmg` and trust it's read right** | 🔤 **Spell or pace it** — "D, M, G" — or it comes out as mush |
| 📝 **Send a 200-word paragraph** | ⏱️ **Keep it short** — long spoken answers get talked over or forgotten |

> [!TIP]
>
> WHY THIS MATTERS TODAY
>
> Every one of these is something you'll *hear* your own agent get wrong the first time you call it — and then fix. The Slack-install scenario was chosen precisely because it's full of URLs, file names, and step-by-step instructions: the exact things voice is worst at.
>

> [!IMPORTANT]
>
> 💡 THE MINDSET SHIFT FOR THE WHOLE WORKSHOP
>
> A few years ago, the reason voice agents were bad was *technology* — speech recognition mangled your words, the models weren't good enough, the latency was hopeless. That era is largely over. The models are fast and accurate; the pipeline hits its sub-second budget. So the thing that now separates an agent people love from one they hang up on isn't the tech — **it's the design:** how it takes turns, how it paces a URL, how it recovers when it mishears, when it hands off to a human.
>
> That's the single most useful sentence you can carry into a customer conversation: *"the technology is no longer the bottleneck — the design is."* Everything you build and tune today is design work, not plumbing. That's exactly why it's worth doing by hand.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Why a business actually wants this

Not "because AI is cool." Voice agents earn their place on hard numbers — phone support is expensive, slow to staff, and never sleeps, while most calls are the *same handful of questions* asked over and over.

![Why A Business Actually Wants This](./assets/002_WHY_A_BUSINESS_ACTUALLY_WANTS_THIS.png)

The Slack-install line you're building is a toy version of a real pattern: a **tier-one support agent** that handles the FAQs by voice, does the boring walkthroughs perfectly every time, and hands the genuinely stuck callers to a human who can already see what was tried. That's a story you can tell a customer on Monday.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📞 Hear one right now (optional)

Before you build anything, you can call a *real, live* Agentforce voice agent Salesforce runs. Do it on speaker if you're near others — it's the fastest way to calibrate what "good" sounds like.

![Salesforce's Real Help Line](./assets/003_SALESFORCE_REAL_HELP_LINE.png)

![A Second Demo Line](./assets/004_A_SECOND_DEMO_LINE.png)

> [!IMPORTANT]
>
> LISTEN FOR THESE
>
> How fast does it answer? Can you cut it off mid-sentence (that's called *barge-in*)? Does it sound like it's reading, or talking? Keep those in mind — in a few hours you'll be judging your own agent on exactly this.
>

![Or see the full demo — the EDO line](./assets/005_OR_SEE_THE_FULL_DEMO—THE_EDO_LINE.png)

> [!TIP]
>
> 🔒 IF SOMEONE ASKS "WHERE DOES MY VOICE GO?"
>
> Plain-language answer, true for every one of these lines: the audio is handled by speech sub-processors under **Zero Data Retention** — processed to transcribe or speak, then **discarded, never used to train models,** and the Trust Layer masks PII and keeps an audit log. You'll get the full version in Section 2.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Where we're headed

- [X] ⚡ **I can explain** why sub-second response time is the make-or-break metric for voice.
- [X] 🎙️ **I can name** three ways a voice answer differs from the same answer in chat.
- [X] 💼 **I can give** a customer one concrete business reason to want a voice agent.

Next up — **How Voice Actually Works** — opens the pipeline and shows you exactly where that half-second is spent.

[🔝 Back to **Top**](#-table-of-contents)

---

## Where this comes from

- [Salesforce Engineering — How AI-Driven Testing Enabled Sub-Second Latency for Agentforce Voice (the TTFA budget)](https://engineering.salesforce.com/how-ai-driven-testing-enabled-sub-second-latency-for-agentforce-voice/)
- [Salesforce Help — Agentforce Voice product overview and voice instruction guidance (spoken-delivery guardrails)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)
- [Voice UX for Agentforce (Philipp Hänggi) — "the technology is no longer the bottleneck, the design is" framing](https://www.salesforce.com/blog/voice-design-principles/)
- [Salesforce — the 1-800-NO-SOFTWARE help line (live Agentforce voice agent) and the always-on demo lines](https://www.salesforce.com/agentforce/voice/)
- [Trailhead — Agentforce Voice Quick Look](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back **0️⃣ BEFORE WE BEGIN • Start Here**](../000_Start-Here/README.md) · [↪️ Next **2️⃣ CONCEPT • How Voice Actually Works**](../002_How-Voice-Actually-Works/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---