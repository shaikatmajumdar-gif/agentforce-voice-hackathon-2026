# TMT Builder - AF Voice Hackthon 2026 • CONCEPT • Telephony & Channels

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/03-telephony-and-channels)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

> [!IMPORTANT]
>
> 🏠 Pre-work reading · ~10 min · a preview of what you'll wire · 4 of 4 done
>

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md)

---
---

[↩️ Back **2️⃣ CONCEPT • How Voice Actually Works**](../002_How-Voice-Actually-Works/README.md) · [↪️ Next **4️⃣ BUILD • Build Lab-1 • Create Your Agent**](../../001_Live-Session/004_Build-Lab-1_Create-Your-Agent/README.md)

---
---

> [!IMPORTANT]
>
> BY THE END OF THIS SECTION
>
> You'll understand **the five things a phone call passes through** before it reaches your agent, because across Lab 1 (Section 4) and Lab 2 (Section 5) you'll build four of them yourself. You'll also know why we claim a **native number** (not a partner one), and where phone fits next to web and mobile.
>

## 📋 Table of Contents

- [Follow a call from the phone to the agent](#follow-a-call-from-the-phone-to-the-agent)
- [Two ways a call physically reaches your agent: PSTN vs SIP](#two-ways-a-call-physically-reaches-your-agent-pstn-vs-sip)
- [Native vs partner numbers — and why it matters which button you press](#native-vs-partner-numbers--and-why-it-matters-which-button-you-press)
- [Phone isn't the only channel — it's just today's](#phone-isnt-the-only-channel--its-just-todays)
- [A quick word on IVR — and why we're skipping the maze](#a-quick-word-on-ivr--and-why-were-skipping-the-maze)
- [✅ Ready-check before you build](#-ready-check-before-you-build)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## Follow a call from the phone to the agent

When you dial the number you're about to build, your voice doesn't teleport to the agent. It travels a short chain, and **every link is something you configure or claim.** Click each link to see what it does — and, just as usefully, *what a caller hears when that link is broken.* This is the exact chain you'll assemble in Lab 2 (Section 5).

![Follow A Call From The Phone To The Agent](./assets/000_FOLLOW_A_CALL_FROM_THE_PHONE_TO_THE_AGENT.png)

> [!IMPORTANT]
>
> WHY WE WALK THIS NOW
>
> Nearly every "I dialed and nothing happened" moment in Lab 2 is one broken link in this chain. If you can picture the chain, you can diagnose your own call in ten seconds instead of ten minutes.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Two ways a call physically reaches your agent: PSTN vs SIP

You'll see these two acronyms everywhere in telephony. The difference is simply how the call travels — over the old phone network, or over the internet.

![PSTN vs SIP](./assets/001_PSTN_VS_SIP.png)

> [!IMPORTANT]
>
> THE ONE-LINER FOR A CUSTOMER
>
> *"PSTN is the phone number anyone can dial. SIP is how we plug your existing phone system in."* Today we're doing the first one, because nothing beats "call this number right now."
>

> [!IMPORTANT]
>
> ➕ THERE'S A THIRD PATH YOU'LL HEAR ABOUT: DVR
>
> **DVR — Dynamic Voice Routing** is a newer connection option that sits alongside PSTN and SIP when you connect partner telephony. It's configured much like SIP, but the call can be dynamically routed rather than pinned to one fixed path. You won't touch it today — just recognize the three names together: **PSTN** (dial a number), **SIP** (plug in an existing system), **DVR** (dynamically-routed partner telephony). Full definition in the Section 9 glossary.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Native vs partner numbers — and why it matters which button you press

There's more than one way to get a phone number into Salesforce, and this trips up almost everyone the first time. The two options behave *completely differently,* so getting this right is the difference between a call that works and a silent hour of debugging.

![Native vs Partner Numbers](./assets/002_NATIVE_VS_PARTNER_NUMBERS.png)

> [!IMPORTANT]
>
> ⚠️ THE ONE INSTRUCTION TO REMEMBER FOR LAB 2
>
> When you claim your number, start from **Communication Channels** — and once you begin the New Number wizard, **don't click away to another Setup page until it finishes.** Leaving mid-wizard is the #1 reason a number gets claimed but never shows up. The lab will remind you again, in bold, at the exact moment it matters.
>

---

## Phone isn't the only channel — it's just today's

The same agent brain can meet people through different channels. You're building for phone because it's the most demanding and the most fun to demo, but the concepts carry straight across.

![Phone isn't the only channel — it's just today's](./assets/003_PHONE_IS_NOT_THE_ONLY_CHANNEL.png)

> [!TIP]
>
> WHY THIS IS GOOD NEWS FOR YOU
>
> The agent you build and teach today isn't phone-only. Once it's good on the hardest channel, pointing it at web or in-app voice is mostly plumbing — the hard part, the conversation design, is already done.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## A quick word on IVR — and why we're skipping the maze

Old phone systems used **IVR** — "Interactive Voice Response," the *"press 1 for sales, press 2 for support"* menus everyone hates. They exist because a dumb system needs you to do the routing by pressing buttons.

A voice agent flips that: **you just say what you want** and it figures out where to go. No menu tree, no "that was not a valid option." Your Slack-install agent is the whole "menu" — the caller talks, it helps, and if it's stuck it hands off to a human with context. That's the upgrade you're demonstrating today.

[🔝 Back to **Top**](#-table-of-contents)

---

### ✅ Ready-check before you build

- [X] 🔗 **Call routing chain:** I can name the chain a call travels: `phone` → `number` → `channel` → `flow` → `agent`.
- [X] 🌐 **PSTN vs. SIP:** I can explain PSTN vs. SIP in one sentence each.
- [X] 📞 **Claiming a native number:** I know to claim a native number from **Communication Channels** — and not to navigate away mid-wizard.
- [X] 📱 **Omnichannel reach:** I can name three channels the same agent could serve (`phone`, `web`, `in-app`).

That's the last of the concepts. On the day, we start building straight away: **Build Lab 1** spins up your agent and teaches it to help with Slack.

[🔝 Back to **Top**](#-table-of-contents)

---

## Where this comes from

* [Salesforce Help — _Agentforce Voice_ channel setup: _Procure a Number_ and _Create a Voice Channel_ (the Communication Channels path)](https://help.salesforce.com/s/articleView?id=ai.agent_voice_channel.htm&language=en_US&type=5)
* [Salesforce Help — _Voice Channel Types_ (native PSTN vs partner/SIP telephony)](https://help.salesforce.com/s/articleView?language=en_US&id=ai.agent_connect_telephony_parent.htm&type=5)
* [Salesforce Help — _Agentforce in Service Channels_ (phone, web, and in-app voice)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back **2️⃣ CONCEPT • How Voice Actually Works**](../002_How-Voice-Actually-Works/README.md) · [↪️ Next **4️⃣ BUILD • Build Lab-1 • Create Your Agent**](../../001_Live-Session/004_Build-Lab-1_Create-Your-Agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---