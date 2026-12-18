# TMT Builder - AF Voice Hackthon 2026 • CONCEPT • How Voice Actually Works

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/02-how-voice-works)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md)

---
---

[↩️ Back **1️⃣ CONCEPT • Why Voice Matters**](../001_Why-Voice-Matters/README.md) · [↪️ Next **3️⃣ CONCEPT • Telephony And Channels**](../003_Telephony-And-Channels/README.md)

---
---

> [!IMPORTANT]
>
> BY THE END OF THIS SECTION
>
> You'll be able to trace **a spoken sentence all the way through the pipeline and back,** say where every millisecond goes, and explain the one clever trade-off that makes voice fast enough to feel human — the **Unified Planner** inside the Atlas Reasoning Engine.
>

## 📋 Table of Contents

- [The round trip, in three moves](#the-round-trip-in-three-moves)
- [⏳ Two different clocks: call-setup delay (PDD) vs. the talking budget](#-two-different-clocks-call-setup-delay-pdd-vs-the-talking-budget)
- [Voice ≠ chat: the same answer, rebuilt](#voice--chat-the-same-answer-rebuilt)
- [Why a business actually wants this](#why-a-business-actually-wants-this)
- [📞 Hear one right now (optional)](#-hear-one-right-now-optional)
- [Where we're headed](#where-were-headed)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## The round trip, in three moves

When you speak to a voice agent, your words make a round trip through **three moves: listen, think, speak.** Each one is handled by a specialist. Around them are two things that aren't moves: the phone line carrying the audio, and the moment the caller hears the reply. Press **▶ Play** to step through at a readable pace, or **click any card** to jump to it.

![The Round Trip, In Three Moves](./assets/000_THE_ROUND_TRIP_IN_THREE_MOVES.gif)

![The Budget Is The Whole Story](./assets/001_THE_BUDGET_IS_THE_WHOLE_STORY.png)

[🔝 Back to **Top**](#-table-of-contents)

---

## ⏳ Two different clocks: call-setup delay (PDD) vs. the talking budget

The sub-second budget above is the **talking** clock — how fast the agent replies once you're connected. But there's a second clock that runs before anyone says a word: the wait between when you finish dialing and when you hear the first ring. The industry name for it is **PDD — Post-Dial Delay,** and it's a completely separate thing from your pipeline latency. Confusing the two sends people debugging the wrong part.


| 🔍 Aspect | 📞 Post-Dial Delay (PDD) | 🗣️ Mouth-to-ear / pipeline latency |
| :--- | :--- | :--- |
| ⏱️ **When** | Before ringing — call setup | During the conversation — each turn |
| 💡 **What it is** | Dial → first ringback (the `SIP INVITE` → `180 Ringing` gap) | You stop talking → agent's first audio back |
| 🎛️ **Who controls it** | 🌐 The carriers and route the call takes — outside Salesforce | ⚙️ The STT → planner → TTS pipeline — the thing you tune |
| 🚦 **Good / bad** | ✅ Local ≈ under 2 s<br>⚠️ International 5–10 s and variable | ✅ Under ~1 s total<br>⚠️ Over ~300 ms one-way and callers talk over each other |

The best way to feel the difference is to place a call. Pick a caller location and watch the `INVITE` travel hop-by-hop to the Agentforce number — the timer is the PDD building up as it goes, and the marker drops onto the industry benchmark scale when it finally rings.

![Two Different Clocks: Call-Setup Delay (PDD) vs. The Talking Budget](./assets/003_TWO_DIFFERENT_CLOCKS-CALL_SETUP_DELAY_(PDD)_VS_THE_TALKING_BUDGET.gif)

> [!IMPORTANT]
>
> 🌍 The two takeaways for a customer conversation
>
> (1) If "the call takes ages to connect" but the conversation is snappy once it starts, that's PDD / carrier routing — **not your agent.** Because every transit carrier picks its own cheapest onward route (**least-cost routing**), an international path — and its delay — changes call to call, so PDD is a range, not a fixed number. (2) When you benchmark call performance, **test from inside the destination country;** an international test call measures the world's phone network, not Agentforce.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Go deeper — the full journey a call takes 🧭

The round trip above shows **what happens** to a sentence: three moves, plus the line and the result. This map shows **where it happens:** the **five service tiers** a real call passes through. They're two views of the same call, so here's how they line up. You don't need to memorize them. But knowing the map means that when something breaks on a customer's agent, you know *which tier to open first* instead of guessing.

| 🔄 Round trip (what happens) | 🏗️ Service tier (where it happens) |
| :--- | :--- |
| 📞 **Carry, inbound:** the caller's audio arrives | 📱 `1 Clients` → ☎️ `2 Telephony provider` |
| 👂 **Move 1 · Listen** *(speech → text)* | 🎙️ `3 Conversation Platform` *(media + live transcription)* |
| 🧠 **Move 2 · Think** | 🤖 `4 Agent AI + Planner` *(your subagents and instructions)*, calling the LLM via 🚪 `5 Gateway` |
| 🗣️ **Move 3 · Speak** *(text → speech)* | 🔊 `5 Gateway + Speech` |
| 📞 **Carry, outbound**, then ✅ **First audio** | 🔁 Back out through `3` → `2` → `1` to the caller's phone |

Press **▶ Play the call** and watch the voice travel. **Click any tier** to see what it does — and peek at the component behind it.

![The Full Journey A Call Takes](./assets/004_THE_FULL_JOURNEY_A_CALL_TAKES.gif)

> [!IMPORTANT]
>
> Why this matters for the build
>
> Almost everything you'll touch today lives in **tier 4** — subagents, actions, instructions, the planner's behavior. Tiers 2, 3 and 5 are mostly set up once and left alone. So when your agent misbehaves in the labs, *start at tier 4* — that's where your build decisions actually land.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 The Unified Planner — the clever bit

The "Think" stage is where the **Atlas Reasoning Engine** lives — the brain behind every Agentforce agent. Reasoning is powerful precisely because it can be thorough: it can loop over its own answers to check and improve them. That thoroughness costs time. On a webpage, nobody minds. On a phone call, it would blow the budget on the very first word.

So Atlas runs the **Unified Planner** — one planner that now serves both chat and voice, and adapts how hard it thinks to the channel it's in. On voice it takes the fast, focused path and layers on spoken-delivery smarts. Here's the trade, honestly:

![alt text](image.png)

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

[↩️ Back **1️⃣ CONCEPT • Why Voice Matters**](../001_Why-Voice-Matters/README.md) · [↪️ Next **3️⃣ CONCEPT • Telephony And Channels**](../003_Telephony-And-Channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---