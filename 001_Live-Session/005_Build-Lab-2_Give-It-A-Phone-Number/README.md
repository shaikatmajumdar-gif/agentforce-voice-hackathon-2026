# TMT Builder - AF Voice Hackthon 2026 • BUILD • Build Lab-2 • Give It A Phone Number

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/05-build-lab-2)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

> [!IMPORTANT]
>
> 📞 Hands-on · Steps 1–2 in pre-work · Steps 3–6 live (~30 min) · Steps 7–8 homework · 9 of 11 done
>

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md)

---
---

[↩️ Back **3️⃣ CONCEPT • Telephony And Channels**](../../000_Pre-Work/003_Telephony-And-Channels/README.md) · [↪️ Next **5️⃣ BUILD • Build Lab-2 • Give It A Phone Number**](../../001_Live-Session/005_Build-Lab-2_Give-It-A-Phone-Number/README.md)

---
---

![Lab-2 • Give It A Phone Number](./assets/000_LAB-2_GIVE_IT_A_PHONE_NUMBER.png)

![Lab-2 • Give It A Phone Number • Summary](./assets/001_LAB-2_GIVE_IT_A_PHONE_NUMBER-SUMMARY.png)

## 📋 Table of Contents

- [1️⃣ Claim your own US number (🏠 pre-work)](#1️⃣-claim-your-own-us-number--pre-work)
- [2️⃣ Pin the language to en_US](#2️⃣-pin-the-language-to-en_us)
- [3️⃣ Confirm the audio path (you did this in pre-work)](#3️⃣-confirm-the-audio-path-you-did-this-in-pre-work)
- [4️⃣ Teach it to help with Slack](#4️⃣-teach-it-to-help-with-slack)
- [5️⃣ Preview it — hear your agent](#5️⃣-preview-it--hear-your-agent)
- [You built a thing that speaks 🎉](#you-built-a-thing-that-speaks-)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## 1️⃣ Claim your own US number (🏠 pre-work)

🏠 Done in pre-work? If your number already shows Live, skip to Step 3.

![Claim your own US number](./assets/002_CLAIM_YOUR_US_NUMBER.png)

1. A **Procure New Numbers** window opens. Country **United States (+1)**, Number Type **10-Digit Long Code** → Next.

2. Enter an **area code or prefix** (any US one you like — e.g. your hometown) → Search.

3. Pick a number from the list → Next → review → Finish.

4. **Stay on this page** until the wizard closes. You'll also get a confirmation email.

5. Click the Numbers tab at the top of Communication Channels. Your new number is listed there with its **provisioning status**.

![Communication Channels • Requested](./assets/003_COMMUNICATION_CHANNELS_REQUESTED.png)

> Right after claiming: **Numbers** tab, status **Requested**.

![Communication Channels • Live](./assets/004_COMMUNICATION_CHANNELS_LIVE.png)

> A few minutes later: status **Live**.

![alt text](./assets/005_CLAIM_YOUR_US_NUMBER-SUMMARY.png)

---

## 2️⃣ Confirm the number is Live (🏠 pre-work)

🏠 Done in pre-work? If your number already shows Live, skip to Step 3.

A number can't be called until it flips from **Requested** to **Live**. This usually takes a couple of minutes.

![Confirm the number is Live](./assets/006_CONFIRM_THE_NUMBER_IS_LIVE.png)

Click the **↻ refresh** button above the list every 30–60 seconds until it reads **Live**. If you're doing this in pre-work, you can close the tab and check back later.

![Confirm the number is Live - Summary](./assets/007_CONFIRM_THE_NUMBER_IS_LIVE-SUMMARY.png)

[🔝 Back to **Top**](#-table-of-contents)

---

## 3️⃣ Commit your agent, then activate it

[🔝 Back to **Top**](#-table-of-contents)

---

## 4️⃣ Build the Inbound Routing flow

[🔝 Back to **Top**](#-table-of-contents)

---

## 5️⃣ Create the voice channel, wired to Inbound Routing, and switch it on

[🔝 Back to **Top**](#-table-of-contents)

---

## 6️⃣ Connect the agent to Telephony

[🔝 Back to **Top**](#-table-of-contents)

---

## 7️⃣ Give it an escape hatch: build and attach the Escalation Flow (🎒 homework)

[🔝 Back to **Top**](#-table-of-contents)

---

## 8️⃣ Tune how it sounds (🎒 homework, and fun)

[🔝 Back to **Top**](#-table-of-contents)

---

## You built a thing that speaks 🎉

- [X] 🌐 **Agent & language:** My agent exists and its language is pinned to `en_US`.
- [X] 🔗 **Trusted URLs & CORS:** All five **Trusted URLs** + **CORS** are in place — the audio path is clear.
- [X] 🤖 **Install Slack subagent:** It has an **Install Slack** subagent with voice-aware instructions, and I committed a version.
- [X] 🔊 **Voice verification:** I heard it talk back to me in **Preview**.

Next — **Build Lab 2** — you give this agent a real phone number and wire up the chain you clicked through in Section 3.

[🔝 Back to **Top**](#-table-of-contents)

---

## Where this comes from

- [Salesforce Help — _Agentforce Voice_ agent setup and in-browser _Voice Preview_ (available automatically for a Service Agent; Telephony is only for a real phone number)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)
- [Salesforce Help — _Trusted URLs_ and _CORS_ configuration for in-browser voice preview (including your org's My Domain URL)](https://help.salesforce.com/s/articleView?id=xcloud.security_external_interactions.htm&type=5)
- [Trailhead — _Build an Agentforce Service Agent_ (subagents, descriptions, instructions)](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder/build-with-agentforce-builder)
- TMT technical review, Nov 2026 (Sarah Morton, Lucy McClelland) — template subagents, Allowed Languages / Agent Script check, Preview mic steps
- Internal E2E setup notes — the audio-path allow-list (verified against the live release during the org pass)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back **3️⃣ CONCEPT • Telephony And Channels**](../../000_Pre-Work/003_Telephony-And-Channels/README.md) · [↪️ Next **5️⃣ BUILD • Build Lab-2 • Give It A Phone Number**](../../001_Live-Session/005_Build-Lab-2_Give-It-A-Phone-Number/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---