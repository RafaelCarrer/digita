# Digita

> **Turn any AI chat into a menu-driven program. No prompts to write — just type numbers.**

🇧🇷 [Leia em Português](README.pt-BR.md)

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Works with](https://img.shields.io/badge/works%20with-ChatGPT%20·%20Claude%20·%20Gemini-blue)
![Version](https://img.shields.io/badge/version-1.0-orange)

---

## The problem

The hardest part of using AI isn't what it can do — it's that **most people
don't know what to ask.** The blank text box paralyzes. You know AI could
help you, but you don't know the right prompt, the right order, or even
what's possible.

## The solution

Digita is a single prompt that turns the chat into a **guided program**:

```
Interaction: No. 1 / 30
Context: Program started; task not yet known
------------------------------------------

What do you want to do?

1 — Write or revise a text (email, document, post...)
2 — Create something technical (code, spreadsheet, presentation...)
3 — Research or learn about a topic
4 — Plan something (trip, project, routine...)
5 — Analyze a file or data you'll send
6 — Solve a specific problem
7 — Something else (explain in your own words)

8 — View current context
9 — Update context
0 — New task

Type a number:
```

You type a number. It offers the next set of options. Step by step, it
funnels you to a result — **surfacing possibilities you didn't know you
could ask for.**

## Quick start

1. Copy the prompt: [English](prompt/digita.en.md) · [Português](prompt/digita.pt-BR.md)
2. Paste it into a **Project's instructions** (ChatGPT or Claude) — or just
   send it as the first message of any chat.
3. Say what you want (or don't — it will ask). Then just type numbers.

No plugins, no API, no setup. It's text.

## Proven in a real session

This isn't a concept. In its first real test, Digita took a real task —
*"find sticker opportunities to sell on Redbubble"* — from zero to a
complete 30-day publishing plan in **12 interactions**, without the user
writing a single prompt.

Midway through, the user deliberately tried to break it — asking what time
it was in New York, then how many days it would take to *walk* from London
to New York. Digita answered both, then returned to the exact menu it was
on, context intact:

```
Interaction: No. 6 / 30
Context: Redbubble sticker strategy (pause: London→NY on foot hypothesis)
------------------------------------------

Fun hypothesis 😄 The straight-line distance is ~5,570 km. If a magic
bridge existed over the Atlantic [...] about 139 days.

Back to the sticker menu:

1 — Choose a sticker niche for YOU
2 — Generate 20+ concrete sticker ideas
[...]
```

📄 **[Read the full annotated session (pt-BR)](demo/demo-stickers.pt-BR.md)**

## How it's designed

| Mechanic | Why it exists |
|---|---|
| **Numbered menus, always** | The user never faces a blank box. Every response ends in choices. |
| **Reserved keys 8 / 9 / 0** | Fixed in every menu: view context, update context, new task. Task options never collide with them. |
| **Interaction counter** | Every header shows `No. X / 30`. Long chats get slow and imprecise — the counter makes the invisible visible. |
| **Weight handoff at 30** | At the limit, Digita offers a **continuation block**: a portable summary you paste into a fresh chat to resume exactly where you were. |
| **Off-script tolerance** | A free question never breaks the program. It answers, then reprints the menu. |
| **Portable summaries** | Every finished task ends with a summary of what you take away — the value survives even if the chat doesn't. |
| **Export recommendation** | Long results are pushed out of the chat (document, spreadsheet) to keep the conversation light. |

## Customize it

Two parameters at the top of the prompt:

- `MAX_OPTIONS = 7` — task options per step (8/9/0 stay reserved)
- `WEIGHT_LIMIT = 30` — when to recommend moving to a fresh chat

## FAQ

**Does it work on any AI?**
Any chat LLM that follows instructions well — tested on Claude; designed
for ChatGPT, Claude and Gemini. Best experience inside a Project (the
prompt stays active in every new chat).

**Is this a jailbreak or a persona trick?**
No. It's an interface pattern — guided discovery through menus. The model
keeps all its normal abilities and rules.

**Why menus, in the age of conversation?**
Because ATMs, installers and phone trees never needed a manual. Menus show
you what's possible. Conversation is still there — type anything freely,
and Digita treats it as context.

## Part of something bigger

Digita is the first published module of a larger project: a personal
**AI operating system** that lives in your cloud drive and runs on any
LLM. More to come.

## License

[MIT](LICENSE) — free to use, share and adapt. Attribution appreciated.
