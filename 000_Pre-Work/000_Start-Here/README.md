# TMT Builder - AF Voice Hackthon 2026 • BEFORE WE BEGIN • Pre-Work

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/00-start-here)**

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

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md) · [↪️ Next **1️⃣ CONCEPT • Why Voice Matters**](../001_Why-Voice-Matters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---

> [!IMPORTANT]
>
> BY THE END OF THIS PAGE
>
> You have your own **STORM demo org,** Data 360 and call transcription are switched on, the browser audio path is cleared, and **your phone number is already claimed.** Do all of this **at least a day before** the session — most of the hour is waiting for things to spin up, and a gap found on the day is a lost session.
>

## 📋 Table of Contents

- [Time Estimate](#time-estimate)
- [🇦 · Get your STORM demo org (~5 min + ~30 min wait)](#--get-your-storm-demo-org)
- [🇧 · Set up Data Cloud and Agentforce, then turn on Session Tracing and transcription (~5 min + ~30 min wait
)](#--set-up-data-cloud-and-agentforce-then-turn-on-session-tracing-and-transcription)
- [🇨 · Clear the browser audio path (the silent killer) (~8 min)](#--clear-the-browser-audio-path-the-silent-killer)
- [🇩 · Claim your phone number now, so it's Live on the day (~5 min + a few min wait)](#--claim-your-phone-number-now-so-its-live-on-the-day)
- [✅ VERIFY: THE TWO-MINUTE SMOKE TEST (DO IT THE DAY BEFORE)](#-verify-the-two-minute-smoke-test-do-it-the-day-before)
- [What you need — and what you don't](#what-you-need--and-what-you-dont)
- [Optional: 20 minutes of warm-up](#optional-20-minutes-of-warm-up)
- [Getting unstuck](#getting-unstuck)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## Time Estimate
**Your org: four parts, about an hour, mostly waiting**


> [!IMPORTANT]
>
> **Do this at least a day before, not on the day**
>
> The org takes ~30 minutes to spin up and Data 360 another ~30 to switch on. Started the day before, that's background waiting. Started on the day, it's half your session gone. If anything looks wrong, post in the help channel straight away.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🇦 · Get your STORM demo org

> DO THIS
>

1. In Slack, open the **STORM** app (search "STORM" in the Slack sidebar under Apps). On its Home tab, click ⚡ Request an org.

![Storm App](./assets/000_STORM_APP.png)

2. Choose **The Simple Demo Org | Rebased** (the SDO, usually the first one in the list) → Spin Up.

![Request An Org](./assets/001_REQUEST_AN_ORG.png)

3. **Create an Org Name** you'll recognize later, e.g. `AFV-Hackathon-2026`.

4. **Access Period:** choose **30 days**. 180 days needs a linked Org62 opportunity; if you don't have one, 30 days is right.

5. Tick **"I confirm that I will not give customers access to this Demo Org."**

6. Request Org.

![Configure Org](./assets/002_CONFIGURE_ORG.png)

7. Wait. It can take up to **~30 minutes.** STORM messages you when the org is ready. Click Login in that message.

8. Salesforce emails you a **verification link.** Click it to finish logging in. Bookmark the org and save the credentials somewhere safe.

> [!TIP]
>
> ⚠️ Not now: on Dec 17 2026, before the session, use one Salesforce org only
>
> Before the session, log out of every other Salesforce org in Chrome (work orgs, other demo orgs, Trailhead playgrounds) and log in only to this one. Being signed in to several orgs at once is a common cause of "wrong org" and audio-permission confusion mid-lab.
>

> [!IMPORTANT]
>
> ✓ Verify
>
> You're logged in to your own STORM org, and it opens on the Q Branch app, which you'll use in Part B.
>

> [!TIP]
>
> Stuck?
>
> No STORM app in Slack, or the request failed? Post in the help channel with a screenshot. No verification email after a few minutes? Check spam, then click Login in STORM again. Don't request several orgs "to be safe". One is all you need.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🇧 · Set up Data Cloud and Agentforce, then turn on Session Tracing and transcription

**Data Cloud** (Data 360) is what lets you open a call afterwards and read the agent's reasoning (Session Tracing). **Transcription** puts the words of the call on the VoiceCall record. Neither backfills: calls made before you switch them on stay empty.

> DO THIS: 1. Q BRANCH DEMO SETUP (DATA CLOUD + AGENTFORCE)
>

The first time you log in, the org opens on the **Q Branch** app (**Q Home** tab) with a **"Set up your demo org"** window already open. If you don't see it: App Launcher (9-dot menu, top-left) → search Q Branch → open it.

1. Toggle on **Data Cloud | SDO Full Setup…** and **Agentforce | Agent Builder 2.0 Example Agents.** Leave the others off.

2. Apply selections.

![Set Up Your Demo Org.png](./assets/003_SET_UP_YOUR_DEMO_ORG.png)

3. On **Review & run,** click Run Demo Boost, then Finish. Data Cloud provisioning carries on in the background for **~30 minutes.** Meanwhile, do **step 2** (Einstein), **step 4** (transcription), **Part C** and **Part D.** Come back for step 3 (Session Tracing) when it's finished, because it needs Data Cloud.

![Review And Run](./assets/004_REVIEW_AND_RUN.png)

<details>
<summary><strong>Q Branch window never appeared and you can't open the app? Set up Data Cloud by hand</strong></summary>

<br>

Setup → Quick Find: **"Data Cloud Setup"** → **Data Cloud Setup Home** → **Get Started**

![Set Up Data Cloud](./assets/005_SET_UP_DATA_CLOUD.png)

</details>

> DO THIS: 2. CHECK EINSTEIN IS ON
>

Setup → Quick Find: **"Einstein Setup"** → **Einstein Setup** → **Turn on Einstein** = On

It's normally already on in an SDO. If it's off, turn it on.

![Einstein Setup](./assets/006_EINSTEIN_SETUP.png)

> DO THIS: 3. AGENTFORCE SESSION TRACING (AFTER DATA CLOUD FINISHES, ~30 MIN)
>

Setup → Quick Find: **"Einstein Audit"** → **Einstein Audit, Analytics, and Monitoring Setup** → **Agentforce Session Tracing** → turn it **on**

The top of the page should read **Data Cloud Status: Enabled.** If it doesn't, Data Cloud is still provisioning; come back in a few minutes. Turning on Session Tracing also switches on Agent Platform Tracing and Agent Optimization underneath it.

![Einstein Audit Setup](./assets/007_EINSTEIN_AUDIT_SETUP.png)

> DO THIS: 4. CALL RECORDING & TRANSCRIPTION
>

**Setup** → Quick Find: **"Call Recording and Transcription"**

1. Turn **both** settings **ON** (recording and transcription) → Save.

> [!IMPORTANT]
>
> ✓ Verify
>
> Einstein Audit, Analytics, and Monitoring Setup shows **Data Cloud Status: Enabled** and **Agentforce Session Tracing: On.** Einstein is on. Call Recording and Transcription shows **both ON.**
>

> [!TIP]
>
> Stuck?
>
> Can't find Session Tracing? It's not under "Agentforce" in Quick Find. Search `Einstein Audit`. Session Tracing greyed out, or Data Cloud Status not Enabled? Data Cloud isn't finished yet. Give it longer. Can't find "Call Recording and Transcription"? Try Quick Find "Transcription". Still missing? Post in the **help channel (Slack channel #temp-tmt-builder-afvoice-hackathon)**.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🇨 · Clear the browser audio path (the silent killer)

> [!CAUTION]
>
> 🚨 Why this matters
>
> Voice Preview streams live audio to your browser, and Salesforce blocks that traffic unless you allow it. Skip this and in Lab 1 you'll click to talk and get nothing: no audio, no error. You're adding entries to two allow-lists: Trusted URLs and CORS.
>

> First: find your My Domain URL
>

**Setup** → Quick Find: **"My Domain"** → copy **Current My Domain URL**

The page shows it without a protocol, e.g. `trailsignup-…my.salesforce.com`. **Always add https:// in front of your My Domain URL** when you paste it into Trusted URLs and CORS: `https://trailsignup-….my.salesforce.com`. **Don't copy it from the address bar.** In Setup, the address bar shows a `…my.salesforce-setup.com` host, which is the wrong one.

![Setup My Domain](./assets/008_SETUP_MY_DOMAIN.png)

> DO THIS: 1. TRUSTED URLS (FIVE ENTRIES)
>

**Setup** → Quick Find: **"Trusted URLs"** → **New Trusted URL**

For each row, fill in **API Name** and **URL,** leave **CSP Context** at *All*, tick the directives listed, then Save & New. Enter each URL exactly as shown. Only your own My Domain row needs `https://` added.

| 🏷️ API Name (suggested) | 🌐 URL | ✅ Tick these directives |
| :--- | :--- | :--- |
| `AFV_SF_API` | `https://api.salesforce.com` | `connect-src`, `frame-src` |
| `AFV_LiveKit` | `*.livekit.cloud` | `media-src`, `connect-src`, `frame-src` |
| `AFV_LiveKit_WSS` | `wss://*.livekit.cloud` | `media-src`, `connect-src`, `frame-src` |
| `AFV_Test_Service` | `https://test-service.force.com` | `style-src`, `font-src` |
| `AFV_My_Domain` | `https://` + *your Current My Domain URL* | `media-src`, `connect-src`, `frame-src` |

> [!CAUTION]
>
> ⚠️ "Name already exists"?
>
> Demo orgs sometimes ship with an entry already called `myDomain` or similar. That's why the suggested names above all start with `AFV_`. If you get a duplicate-name error, add a suffix (e.g. `AFV_My_Domain_2`). If an existing entry already has the exact same URL and directives, you can skip that row.
>

![Trusted Resource](./assets/009_TRUSTED_RESOURCE.png)

![New Trusted URLs](./assets/010_NEW_TRUSTED_URLS.png)

> DO THIS: 2. CORS (ONE ENTRY)
>

**Setup** → Quick Find: **"CORS"** → **New** → **Origin URL Pattern** = `https://` + your Current My Domain URL → **Save**

CORS rejects the entry without `https://`; the page itself says "The URL must include https://".

![Allow An Origin](./assets/011_ALLOW_AN_ORIGIN.png)

> [!IMPORTANT]
>
> ✓ Verify
>
> Trusted URLs lists your **five** `AFV_` entries with directives set. CORS lists your My Domain URL. That's it: two allow-lists. You'll hear the payoff in Lab 1's Preview.
>

> [!TIP]
>
> `*.livekit.cloud` is the real-time audio transport carrying your voice in the browser. The browser's security policy silently drops it unless it's allowed. "I did everything right and there's no sound" is almost always this. It's the number-one first-time failure.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 🇩 · Claim your phone number now, so it's Live on the day

A new number takes a few minutes to go from Requested to Live. Claim it now and that wait never touches the live session. You're only **claiming** the number here. Connecting it to your agent happens live, in Lab 2.

> [!CAUTION]
>
> ⚠️ Use the right wizard: there are two that look the same
>
> ✅ Setup → Communication Channels → New Number claims a native number that routes to your agent.
>
> ❌ Setup → Agentforce Voice Setup → New Number claims a different kind of number that will not route to your agent. It claims fine, then nothing works, and there's no error.
>

> DO THIS
>

**Setup** → Quick Find: **"Communication Channels"** → **Communication Channels** → **New Number**

1. A **Procure New Numbers** window opens. Country **United States (+1)**, Number Type **10-Digit Long Code** → Next.

2. Enter any US **area code** (e.g. 415, 212, 312) → Search.

3. Pick a number → Next → review → Finish.

4. **Stay on this page until the wizard closes.** Don't open another Setup page mid-claim. If you do, the number may not show up correctly.

5. Click the Numbers tab. Your number shows **Requested.** Click the ↻ refresh button every minute or so until it reads **Live.** You can close the tab and check back later.

![Procure New Numbers](./assets/012_PROCURE_NEW_NUMBERS.png)

**Procure New Numbers:** United States, **10-Digit Long Code** → **Next.**

![New Number Requested](./assets/013_NEW_NUMBER_REQUESTED.png)

![New Number Live](./assets/014_NEW_NUMBER_LIVE.png)

> [!IMPORTANT]
>
> ✓ Verify
>
> Communication Channels → Numbers tab shows your number with status **Live.** Write it down. You'll call it on the day.
>

> [!TIP]
>
> STUCK?
>
> **"You don't have an active license for this phone number type"**: the org can't claim numbers, so post in the **help channel (Slack channel #temp-tmt-builder-afvoice-hackathon)**. **No numbers in the search:** try another common area code. **Email arrived but the number isn't on the Numbers tab:** claim one more. If it happens again, post in the **help channel (Slack channel #temp-tmt-builder-afvoice-hackathon)**. Claim *one* number only; there's no self-serve delete.
>

<details>
<summary><strong>📋 What a voice-ready org needs:</strong> the full prerequisite list, for when you set this up for a customer (click to expand)</summary>

<br>

| ✅ Prerequisite | 💡 Why it's needed |
| :--- | :--- |
| 🏢 **Enterprise or Unlimited Edition,** Lightning Experience | The editions Agentforce Voice is supported on. |
| ☎️ **A supported telephony provider** | Native Salesforce (Agentforce Contact Center), Amazon Connect, or another partner. This is what carries the call. |
| 🎙️ **Service Cloud Voice** enabled | The voice infrastructure Agentforce Voice is built on top of. Needed to test over a real phone. |
| 🔀 **Omni-Channel** enabled | Routes the inbound call to your agent. |
| 🧠 **Einstein / Generative AI** turned on | The reasoning layer. No AI, no agent. |
| ☁️ **Data 360** (Data Cloud) | Recommended for grounding, and required for Session Tracing, which you use to inspect calls. |
| 🔍 **Agent observability + Agentforce Session Tracing** enabled | So every call writes a reasoning trace you can open and evaluate afterwards. |
| 📝 **Call recording & transcription** on | So the `VoiceCall` record carries what was actually said. Off by default, and it doesn't backfill. |

</details>

> [!IMPORTANT]
>
> - **Licenses:** An **Agentforce (for Service) add-on** for the AI capabilities, plus **Service Cloud Voice** for the phone side. Data 360 licenses are supplementary. Your STORM Simple Demo Org bundles what you need for this workshop.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ VERIFY: THE TWO-MINUTE SMOKE TEST (DO IT THE DAY BEFORE)
> Tick these off once you have completed them.

- [X] **Agentforce Studio opens:** App Launcher → type `Agent` → **Agentforce Studio** → **Agents,** and you can see a **New Agent** button.
- [X] **Your number is Live:** Setup → Communication Channels → Numbers tab.
- [X] **Data Cloud Status is Enabled, Session Tracing is on,** and **transcription is ON.**
- [X] **Five `AFV_` Trusted URLs + one CORS entry** are in place, with `https://` on your My Domain URL.

[🔝 Back to **Top**](#-table-of-contents)

---

## What you need — and what you don't

| Status | Item | Why |
| :--- | :--- | :--- |
| ✅ **Need** | 📱 **Your own phone** | You'll provision a real number in your org and call it from your mobile. Any phone, any carrier. No app to install — you just dial a normal phone number. |
| ✅ **Need** | 🧪 **Your STORM demo org** | You request it yourself from STORM (Part A above): The Simple Demo Org, 30 days. It can claim a US phone number, and that's the special ingredient. |
| 🚫 **Don't** | ☎️ **Any telephony experience** | Section 3 covers PSTN, SIP, and the rest from zero. Acronyms get defined, not assumed. |
| 🚫 **Don't** | 🤖 **Prior Agentforce building** | Every click path is spelled out, with a way to check you got it right. |
| 🚫 **Don't** | 💻 **Code** | None. Configuration only. |
| 🚫 **Don't** | 💸 **To pay for the call** | It's a US number; if you're dialing from outside the US, use Wi-Fi calling or ask a facilitator — nobody's expensing a phone bill for this. |

[🔝 Back to **Top**](#-table-of-contents)

---

## Optional: 20 minutes of warm-up
Genuinely optional. The session assumes none of it.

- [Trailhead — Agentforce Voice Quick Look](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look) · ~15 min. The gentlest possible introduction.
- [Salesforce Engineering — How AI-Driven Testing Enabled Sub-Second Latency](https://engineering.salesforce.com/how-ai-driven-testing-enabled-sub-second-latency-for-agentforce-voice/) · the best thing written about why voice is hard. If you read one item, read this one.

[🔝 Back to **Top**](#-table-of-contents)

---

## Getting unstuck

- **Check the hub first.** Every lab step has a "🆘 Stuck?" note for the thing that most commonly goes wrong at that step. It's usually the answer.
- **Then the help channel:** #temp-tmt-bulider-afvoice-hackathon in Slack. Ask anything there, before or during the session. Post a screenshot. It's faster than describing it.
- **Then grab a facilitator** in your breakout room. If it's an org or license problem, they'll get you a fix or a workaround so you're not stuck while everyone else moves on.

> [!IMPORTANT]
>
> If your org breaks mid-session
>
> You won't be left behind. Worst case, a facilitator shares their screen and you call their agent, so you still get the payoff. Then finish your own build afterwards as homework. Your org stays up for a few weeks.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## Where this comes from

> [!NOTE]
>
> - [Salesforce Help — Create a Voice-Enabled Agent (Agentforce Studio click path, permissions)](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/build-your-voice-enabled-agent)
> - [Salesforce Help — Agentforce Contact Center: Procure a Number (Communication Channels, number claiming)](https://trailhead.salesforce.com/content/learn/modules/agentforce-contact-center/set-up-the-foundation-for-agentforce-contact-center)
> - [Salesforce Help — Agentforce Voice Considerations (limits and prerequisites)](https://help.salesforce.com/s/articleView?id=ai.agentforce_voice.htm&language=en_US)
> - Workshop deck: TMT Builder AF Voice Hands-on Workshop (STORM org request steps)
> - TMT technical review, Nov 2026: STORM, Data 360 and transcription setup, Trusted URL names, My Domain URL source
>

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md) · [↪️ Next **1️⃣ CONCEPT • Why Voice Matters**](../001_Why-Voice-Matters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---