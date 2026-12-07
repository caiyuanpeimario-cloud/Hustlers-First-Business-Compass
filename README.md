# Hustler's First Business Compass

An AI application, built in Google AI Studio for ARIN 121 (Queen's University, Fall 2026), that helps first-time founders test a small business idea before they spend money on it.

**Who it is for:** young first-time founders, working alone or in a small team, with a sudden idea for a small business (reselling, freelance services, a small game, a small food business) and no idea where to start.

**What it does:** it collects four required inputs (the idea, skill set, money and hours, and drive), then a council of five advisors tests the idea from different angles: the First Principles Thinker, the Market Scout (uses Google Search), the Operator, the Mentor and the Skeptic. A Chair then gives a verdict (Go, Change it or Don't) with a three-circle fit test (Market, Skill, Drive), a focus list of at most three dated actions for the next 7 days, a starting plan, skill gaps, targets, a demand test and a stop rule.

## Links
- Published app: https://hustler-s-first-business-compass.ai.studio
- Build code (Repository 2): https://github.com/caiyuanpeimario-cloud/Hustlers-First-Business-Compass-Build

## Files in this repository
| File | Purpose |
|---|---|
| `system-prompt-initial.md` | First system prompt, written from the Application Design. |
| `system-prompt-cycle-1.md` | After Cycle 1: scope check as soon as the idea is known; options when inputs conflict; rule for a user who can't choose. |
| `system-prompt-cycle-2.md` | After Cycle 2: the demand test states one target and deadline, and the stop rule reuses them. |
| `system-prompt-cycle-3.md` | After Cycle 3: one shared number-label rule in Response Requirements. |
| `system-prompt-cycle-4.md` | After Cycle 4: always ask who the customers are; if unknown, search and suggest a flagged group. Final tested prompt, used unchanged as the System Instructions in Build. |
| `build-prompt.md` | The main prompt given to Build mode, plus the three follow-up Build requests made during Cycle 5. |

## Models
Playground: Gemini 4 Hydrogen, thinking level High, Grounding with Google Search on. Build app: gemini-4-hydrogen, with gemini-3.1-flash-lite as a backup if the free quota runs out. Free tier only; no billing.

Author: Cai Yuanpei
