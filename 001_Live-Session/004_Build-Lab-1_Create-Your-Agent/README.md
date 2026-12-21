# TMT Builder - AF Voice Hackthon 2026 • BUILD • Build Lab-1 • Create Your Agent

**[Heroku Direct Link](https://af-voice-hackathon-hub-2306f4158cc3.aster-virginia.herokuapp-internal.com/#/s/04-build-lab-1)**

> [!NOTE]
> If the **Heroku Direct Link** doesn't work, don't fret I got you 😊.
>
> That's the whole reason for this repository, your welcome 😊.
>

> [!IMPORTANT]
>
> 🛠 Hands-on — you'll be clicking · 8 of 9 done
>

---
---

[↩️ Back to **TMT Builder - AF Voice Hackthon 2026**](../../README.md)

---
---

[↩️ Back **3️⃣ CONCEPT • Telephony And Channels**](../../000_Pre-Work/003_Telephony-And-Channels/README.md) · [↪️ Next **5️⃣ BUILD • Build Lab-2 • Give It A Phone Number**](../../001_Live-Session/005_Build-Lab-2_Give-It-A-Phone-Number/README.md)

---
---

> [!IMPORTANT]
>
> BY THE END OF THIS LAB
>
> You'll have a **working voice agent** that helps people install Slack — and you'll have **heard it talk back to you in the browser.** It won't have a phone number yet; that's Lab 2. Today's win is: *you built a thing that speaks.*
>

![Build Lab 1 — Create Your Agent](./assets/000_BUILD_LAB_1-CREATE_YOUR_AGENT.png)

> [!TIP]
>
> **HOW EVERY STEP IN THIS LAB IS LAID OUT**
>
> Each step has the same four parts, always in the same place: **the clicks,** a **verify** box (how you know it worked), a **why** box (so you're not just clicking blindly), and a **stuck?** box. Tick each step off as you go — your progress is saved in this browser.
>

> [!IMPORTANT]
>
> **⚠️ Screens shift between releases**
>
> Salesforce renames buttons often. If a label here doesn't match exactly what you see, look for the *nearest thing that means the same* — the shape of the path is stable even when the words move. If you're stuck for more than 2 minutes, wave down a facilitator. Don't lose 15 minutes to a renamed button.
>

## 📋 Table of Contents

- [1️⃣ Create the agent](#1️⃣-create-the-agent)
- [2️⃣ Pin the language to en_US](#2️⃣-pin-the-language-to-en_us)
- [3️⃣ Confirm the audio path (you did this in pre-work)](#3️⃣-confirm-the-audio-path-you-did-this-in-pre-work)
- [4️⃣ Teach it to help with Slack](#4️⃣-teach-it-to-help-with-slack)
- [5️⃣ Preview it — hear your agent](#5️⃣-preview-it--hear-your-agent)
- [You built a thing that speaks 🎉](#you-built-a-thing-that-speaks-)
- [Where this comes from](#where-this-comes-from)

[🔝 Back to **Top**](#-table-of-contents)

---

## 1️⃣ Create the agent

> DO THIS
>
> ![Create The Agent](./assets/001_CREATE_THE_AGENT.png)
>

![Create The Agent • Agentforce Studio](./assets/002_CREATE_THE_AGENT-AGENTFORCE_STUDIO.png)

1. On **"What do you want your agent to do?"**, skip the prompt box. Under **Or, start with a template**, find **Agentforce Service Agent** (the customer-facing support agent, not an employee one) → Select.

![What Do Your Agent To Do](./assets/003_WHAT_DO_YOU_WANT_YOUR_AGENT_TO_DO.png)

2. In **Name your agent: Agent Name** = something you'll recognize on a busy screen, e.g. `Slack Install Helper - [your name]`. The Developer Name fills itself in.

3. **Assign a user record**: keep **New User** selected. That creates a dedicated agent user. Don't pick `Select User` and choose your own admin login: an agent running as you inherits your permissions, which hides access problems until a customer finds them.

4. Let's Go.

![Name Your Agent](./assets/004_NAME_YOUR_AGENT.png)

It opens in Agent Builder. In the **Explorer** on the left, under **Subagents**, the template has added a set of ready-made subagents (*Reservation Management* and about ten others). Clean the list up:

> [!IMPORTANT]
>
> **⚠️ Keep these three. Delete the rest.**
>
> | 🤖 Subagent | ⚙️ What it does | 📋 Action |
> | :--- | :--- | :---: |
> | 🧭 **Agent Router** | Decides which subagent handles each thing the caller says. | ✅ **Keep** |
> | 🚧 **Off Topic** | Politely handles questions your agent isn't built for, instead of guessing. | ✅ **Keep** |
> | ❓ **Ambiguous Question** | Asks a clarifying question when the caller is unclear. | ✅ **Keep** |
> | 🧹 **Everything else** *(Reservation Management, etc.)* | Demo use cases that have nothing to do with installing Slack. | 🗑️ **Delete** |
>

5. For each subagent that **isn't** one of the three above: hover it → click its ⋮ menu → Delete. Deleted ones show ~~struck through~~ until you save. Leave **Agent Router** (the one with the ▶ start icon), **Off Topic** and **Ambiguous Question** exactly as they are.

6. Save (top-right).

![Agentforce Studio • Explorer](./assets/005_AGENTFORCE_STUDIO-EXPLORER.png)

![Agentforce Studio • Agent Summary](./assets/006_AGENTFORCE_STUDIO-AGENT_SUMMARY.png)

Now give it a description. This lives in settings, not the creation wizard:

![Agentforce Studio • Agent Settings • Description](./assets/007_AGENTFORCE_STUDIO-AGENT_SETTINGS_DESCRIPTION.png)

7. Description: *"Helps callers download, install, and sign in to Slack."*

8. Save.

![Agent Details](./assets/008_AGENTFORCE_STUDIO-AGENT_DETAILS.png)

![Create The Agent • Summary](./assets/009_CREATE_THE_AGENT_SUMMARY.png)

[🔝 Back to **Top**](#-table-of-contents)

---

## 2️⃣ Pin the language to en_US

![Good news — Voice Preview is already on](./assets/010_GOOD_NEWS-VOICE_PREVIEW_IS_ALREADY_ON.png)

The one setting that quietly breaks later exercises if it's wrong is the agent's **language**. New agents often come with **English (UK)** allowed alongside US English — and the builder labels make it hard to tell which one is actually in charge. You'll fix it, then prove it.

![Language Settings](./assets/011_LANGUAGE_SETTINGS.png)

1. **Default Language = English**.

2. Under **Allowed Languages** there are two lists side by side: *Available Languages* on the left and *Allowed Languages* on the right. If **English (UK)** is in the right-hand list, click it, then click the **◀ left arrow** between the lists to move it back.

3. The right-hand *Allowed Languages* list should end up **empty**.

4. Save.

![Language Settings • Languages](./assets/012_LANGUAGE_SETTINGS-LANGUAGES.png)

**DO THIS — B. PROVE IT IN AGENT SCRIPT**

The settings screen doesn't show the locale code. Agent Script — the text version of your agent — does.

In Agent Builder → click the **`</>`** icon at the top-right of the editor (switches to Agent Script) → find the `language:` block

![What You Want To See](./assets/013_WHAT_YOU_WANT_TO_SEE.png)

![Pin The Language To en_US](./assets/014_PIN_THE_LANGUAGE_TO_EN-US.png)

[🔝 Back to **Top**](#-table-of-contents)

---

## 3️⃣ Confirm the audio path (you did this in pre-work)

> [!CAUTION]
>
> **🚨 This is the silent killer — check it before Step 5**
>
> If the Trusted URLs and CORS entries are missing, Step 5's Preview opens, you click to talk, and nothing happens — no audio, no warning, no clue. You set these up in Start Here → Pre-work, Part C. This step is just a 60-second check.
>

![Confirm The Audio Path](./assets/015_CONFIRM_THE_AUDIO_PATH.png)

Confirm all **five** pre-work entries are there ( **`AFV_SF_API, AFV_LiveKit, AFV_LiveKit_WSS, AFV_Test_Service, AFV_My_Domain`** ). Then Quick Find CORS and confirm your My Domain URL is listed.

Skipped the pre-work? Do **Start Here → Part C** now (~8 min) — it has the full table with suggested names and directives.

> [!TIP]
>
> **✓ VERIFY**
>
> Five Trusted URLs with directives set, and one CORS entry for your own **`https://YOUR-ORG.my.salesforce.com`**. That's it — two allow-lists.
>

> [!IMPORTANT]
>
> **STUCK?**
>
> Fewer than five entries? Add the missing ones from the pre-work table. Not sure which My Domain URL is yours? Setup → Quick Find: "My Domain" → copy **Current My Domain URL**. Don't copy the address bar — in Setup it shows a **`.salesforce-setup.com`** host, which is the wrong one.
>

[🔝 Back to **Top**](#-table-of-contents)

---

## 4️⃣ Teach it to help with Slack

Right now your agent can talk, but it doesn't know anything. Give it **one subagent** — "help me install Slack" — with clear, *voice-aware* instructions. This is where the concepts from Sections 1–2 become real.

![Teach it to help with Slack](./assets/016_TEACH_IT_TO_HELP_WITH_SLACK.png)

* **Subagent name:** `Install Slack`
* **Description** (how the agent decides this subagent applies): *"The caller wants help downloading, installing, opening, or signing in to the Slack app on their computer or phone."*
* Add the **instructions** below — this is the important part.

![Teach it to help with Slack - Summary](./assets/017_TEACH_IT_TO_HELP_WITH_SLACK_SUMMARY.png)

[🔝 Back to **Top**](#-table-of-contents)

---

## 5️⃣ Preview it — hear your agent

![Preview it — hear your agent](./assets/018_PREVIEW_IT_HEAR_YOUR_AGENT.png)

**DO THIS**

1. Put your **headphones with a mic** on. Laptop speakers cause echo the agent hears as you talking.

2. In Agent Builder, open the **Preview** pane on the right (if it's collapsed, click Preview at the top).

3. At the bottom of the pane is the message box (*"Describe your task or ask a question…"*). Click the **sound-wave icon** ( ![Sound Wave](./assets/019_SOUND_WAVE_ICON.png) ) at its bottom-right corner. Don't type and press send.

4. Chrome pops up *"… wants to use your microphone"* → Allow while visiting the site. (Only the first time.)

5. Wait for the agent's greeting, then say: *"Hi, I need to install Slack."*

6. Answer its question about your device, let it lead you one step, then try **interrupting it** mid-sentence to see how it handles barge-in.

![Slack Install Helper](./assets/020_SLACK_INSTALL_HELPER.png)

> Click the **sound-wave icon** → Chrome asks → **Allow while visiting the site.**
>

![Slack Install Helper - Preview](./assets/021_SLACK_INSTALL_HELPER-PREVIEW.png)

> You're live when the bar reads **Connected to voice chat**. Just talk. ✕ ends it.
>

![Preview it — hear your agent — summary](./assets/022_PREVIEW_IT_HEAR_YOUR_AGENT_SUMMARY.png)

[🔝 Back to **Top**](#-table-of-contents)

---

### You built a thing that speaks 🎉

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