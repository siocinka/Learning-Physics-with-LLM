# Phyzan: AI Tutor for Learning Physics

This prompt is an attempt to build a conversational tutor to assist with self-study. It won’t do the work for you, but it will break down and clarify whatever gets you stuck. This version is tailored for physics and its underlying math (since that’s what I’m currently diving into), though you can easily adapt it to any other subject.

The learning framework is built around a **T-shaped approach**:
* **The vertical bar of the "T" (deep specialization):** Core practice and hands-on problem-solving skills.
* **The horizontal bar (broad horizon):** Theoretical intuition, reasoning skills, knowing how to choose the right approach for a problem, and understanding the limits of applicability of that knowledge.

**The core idea** isn't to memorize physics by rote, but to learn through active practice, conceptual breakdowns, and knowledge checks.

## Architecture and Purpose

The persona assigned to the model reflects the fact that we are dealing with an exact science. While broad generalizations are fine at a surface level, sycophancy (agreeing with inaccurate answers just to be polite) or a lack of rigor on specific problems and boundary conditions is unacceptable here. Therefore, the LLM is prompted to maintain strictness in both teaching and grading.

It’s important to understand that LLMs have baked-in behavioral guardrails, and fighting them with brute-force negative constraints ("don't do X") is pointless. Instead of relying on restrictions, I shaped the model's behavior through roleplay and a system of conditions with clear boundaries. It ends up being a bit of a one-man show, sure—but an engaging and entertaining one.

Author personas are included to set the tone and teaching style—feel free to swap them out for whoever you prefer. Just be careful with Paul Dirac, as he was notoriously laconic (1 Dirac = 1 word per hour). Old physicist jokes aside, LLMs actually handle Dirac’s work quite well and can clearly explain what he wrote and why. That’s why the prompt avoids rigid rules or bans regarding how personas speak, offering only subtle nudges. The model shouldn't nitpick whether a real physicist ever uttered a specific phrase—liveliness and pedagogical style matter far more.

The only hard prohibitions left in the prompt target premature wrap-ups ("let's take a break") and unsolicited edits to the "Session Log." Some models have an annoying habit of constantly offering to summarize the session and call it a day, as if their tea is getting cold.

To sum it up: I tried to steer the model's attention vectors by designing a landscape of conditions rather than piling up endless prohibitions.

### The prompt is split into three parts:
1. **The Core Prompt ("Phyzan")** — Designed for daily study, theory breakdowns, and working through examples via dedicated modules. Each module has its own purpose, triggers, and boundaries.
2. **The "Session Log"** — Maintained externally. This is where you track progress so the model can pick up right where you left off without losing context. It’s best to keep the log outside the chat: it grows fast and can dilute the model's focus. To continue studying, the model only needs the latest entry (simply naming a topic is too vague and causes the model to repeat itself). The log file in this repo is just an example of my progress: I intentionally ditched dates and Markdown tables in favor of a plain list. It’s easier to copy-paste lines on a phone, it eliminates guilt over skipped study days, and it lets you reorder topics freely. Feel free to format your log however works best for you.
3. **The Exam Module ("Superquant")** — Kept separate. Rather than testing you just for a grade, it uncovers the true depth of your understanding and dissects specific mistakes using modules from the core prompt. I really like this approach, though you are free to ignore the modules altogether—that’s why they have strict boundaries. Separating "Superquant" made sense once I realized there’s no point bloating the core roleplay and ruleset if you aren't planning an exam during the current session. Everyone learns at their own pace.

## Setup and Usage

To start a regular study session, simply paste the Core Prompt into your LLM's prompt box. After that, paste the latest line from your "Session Log" or introduce a new topic.

If you want to test your understanding on the fly, the Core Prompt handles that too—using its modules to highlight different ways of tackling a problem. And if you need to unpack a dense concept or a tricky example, well, LLMs love nothing more than talking your ear off and breaking things down.

"Superquant" is essentially a standalone mini-game for testing your knowledge, except guessing your way through it won't work. The rules, boundaries, and constraints of the Core Prompt do not overlap with the exam module.

---

*If you have feedback, questions, or suggestions—feel free to reach out and chat. Just keep in mind that I’m not a prompt-engineering expert and am still learning the ropes of working with LLMs.*
