# TMT Builder - AF Voice Hackthon 2026 • CONCEPT • How Voice Actually Works

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/02-how-voice-works)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

> [!IMPORTANT]
>
> 🧪 Interactive — this one is not a slide deck — 6 of 6 done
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
- [Go deeper — the full journey a call takes 🧭](#go-deeper--the-full-journey-a-call-takes-)
- [🧠 The Unified Planner — the clever bit](#-the-unified-planner--the-clever-bit)
- [⏱ Semantic end-pointing — how it knows you're done](#-semantic-end-pointing--how-it-knows-youre-done)
- [🔒 Where your voice actually goes (trust & privacy)](#-where-your-voice-actually-goes-trust--privacy)
- [✅ Check yourself](#-check-yourself)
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

![Two Different Clocks: Call-Setup Delay (PDD) vs. The Talking Budget](./assets/002_TWO_DIFFERENT_CLOCKS-CALL_SETUP_DELAY_(PDD)_VS_THE_TALKING_BUDGET.gif)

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

![The Full Journey A Call Takes](./assets/003_THE_FULL_JOURNEY_A_CALL_TAKES.gif)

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

![The Unified Planner - The Clever Bit](./assets/004_THE_UNIFIED_PLANNER-THE_CLEVER_BIT.png)

> [!IMPORTANT]
>
> **💡 One planner, one engine — how to say it to a customer**
>
> There used to be a separate voice-only planner. That's gone. Today the **Atlas Reasoning Engine** uses a single **Unified Planner** across text and voice — so an agent reasons consistently on every channel, and the planner simply *dials its effort to fit the half-second budget* when the channel is a phone call.
>
> The public brand is the **Atlas Reasoning Engine**; "Unified Planner" is the planner inside it. Lead with Atlas when you talk to customers.
>

### What the planner does that a chat brain never had to

Remember the chat-vs-voice table from Section 1? On voice, the Unified Planner is where a lot of that "rebuilding" actually happens — it shapes answers *for the ear:*

| 🛡️ Guardrail | ⚙️ What it does | 📞 Why it matters on a call |
| :--- | :--- | :--- |
| 🗣️ **Spoken formatting** | ⏸️ Inserts strategic pauses — e.g. separating a house number from a street name, or digits from words | ✍️ `"3229 McKinney"` said as one blur is unusable; paced, it's easy to write down |
| 📏 **Length limits** | ✂️ Keeps responses concise, within word budgets | ⏱️ Long spoken answers get talked over or forgotten — brevity is a feature, not a compromise |
| 🔒 **Content safety** | 🔍 Screens what gets said out loud | 🤝 Same trust bar as everywhere else in the platform |

[🔝 Back to **Top**](#-table-of-contents)

---

## ⏱ Semantic end-pointing — how it knows you're done

Here's a subtle one. How does the agent know you've *finished* talking, so it can start thinking? The naive answer is "wait for silence." But silence is a terrible signal — people pause mid-sentence to think, and a pause is not the end of a turn.

![Semantic end-pointing — how it knows you're done](./assets/005_SEMANTIC_END_POINTING-HOW_IT_KNOWS_YOU_ARE_DONE.png)

> [!IMPORTANT]
>
> YOU'LL HEAR THIS THE MOMENT YOU CALL
>
> When you read a Slack URL out loud with a natural pause in the middle, good end-pointing waits for you; bad end-pointing cuts you off. This is one of the first things you'll test on your own agent in Section 7.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔒 Where your voice actually goes (trust & privacy)

FDEs get asked this in every customer conversation, so it's worth knowing cold. Two providers handle speech: one turns the caller's speech into text, the other turns the agent's reply into speech. Both run **inside the Salesforce trust boundary**, not in someone else's cloud by default.

![Where your voice actually goes](./assets/006_WHERE_YOUR_VOICE_ACTUALLY_GOES.png)

| ❓ Concern | 🛡️ The answer |
| :--- | :--- |
| 🎙️ **Is my audio used to train models?** | 🚫 **No.** Every external LLM provider operates under **Zero Data Retention (ZDR)**. Deepgram uses a dedicated opt-out; audio is not used for model improvement. |
| 🔊 **Is the generated speech stored?** | 🗑️ **No.** ElevenLabs runs in a *"zero retention mode"* — immediate deletion, restricted logging, never sent to a database. |
| ☁️ **Does it leave Salesforce?** | 🔒 **By default it runs inside the trust boundary.** Failover to external infra happens only under ZDR terms. |

[🔝 Back to **Top**](#-table-of-contents)

---

### ✅ Check yourself

- [X] 🎙️ **Three pipeline stages:** I can name the three pipeline stages (`listen` / `think` / `speak`) and roughly what each costs.
- [X] 🏗️ **Five-tier debugging:** Given a symptom, I can say which of the five tiers to debug first — and I know my build work lives in **Tier 4**.
- [X] 🧠 **Unified Planner trade-off:** I can explain the Unified Planner trade-off — one planner across text and voice, running inside the **Atlas Reasoning Engine**, that dials its effort to fit the half-second budget.
- [X] ⏸️ **Semantic end-pointing:** I can explain semantic end-pointing and why silence alone is a bad signal.
- [X] 📞 **PDD vs. pipeline latency:** I can tell apart PDD (call-setup delay, carrier-controlled) from pipeline latency, and know why we benchmark with in-country test calls.
- [X] 🔒 **Trust boundary & ZDR:** I can answer a customer's *"where does my voice go?"* question with the trust-boundary + ZDR story.

[🔝 Back to **Top**](#-table-of-contents)

---

## Where this comes from

* [Salesforce Help — _How Agentforce Voice Works_ (the STT → Atlas Reasoning Engine / Unified Planner → TTS pipeline), and voice instruction guidance (spoken-delivery guardrails)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)
* [Salesforce Engineering — _How AI-Driven Testing Enabled Sub-Second Latency for Agentforce Voice_ (latency budget, semantic end-pointing)](https://engineering.salesforce.com/how-ai-driven-testing-enabled-sub-second-latency-for-agentforce-voice/)
* [_Voice UX for Agentforce_ (Philipp Hänggi) — human turn-transition timing (~200 ms; the ~500–1000 ms "feels broken" threshold) and chained-pipeline vs. speech-to-speech latency](https://www.salesforce.com/blog/voice-design-principles/)
* [Telecom-industry references on _Post-Dial Delay_ — PDD benchmark bands, per-hop signaling cost, least-cost routing, and the setup-delay-vs-voice-latency distinction (internal call-latency explainer)](https://www.cekura.ai/blogs/post-dial-delay)
* [Salesforce Help / Trust — Zero Data Retention and provider deployment terms (Deepgram, ElevenLabs)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back **1️⃣ CONCEPT • Why Voice Matters**](../001_Why-Voice-Matters/README.md) · [↪️ Next **3️⃣ CONCEPT • Telephony And Channels**](../003_Telephony-And-Channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---