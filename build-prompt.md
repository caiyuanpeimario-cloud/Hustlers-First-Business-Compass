Build a web app called "Hustler's First Business Compass". It helps first-time founders test a small business idea with a council of five AI advisors and a Chair, then gives a verdict and a starting plan they can act on this week.

AI behaviour
- The System Instructions in this project's settings are the tested rules for the app's AI. Use that text, unchanged and complete, as the system instruction for every Gemini call the app makes. Do not shorten, summarize or rewrite it.
- Turn on Google Search grounding for every call (the Market Scout advisor needs it). Show the source links the model returns.
- Send the whole conversation so far with every call, so the AI remembers earlier answers.
- Show a loading message, "The council is thinking…", while waiting for a reply.

Screen 1 — Start form
- Title, and one line under it: "Test your business idea before you spend money on it."
- Fields:
  1. Your idea: what you want to sell or do (text area, required)
  2. Who your customers are (text field, optional; placeholder "e.g. Queen's students looking for cheap everyday sneakers. Leave blank if you don't know.")
  3. Online or in person (choice: Online, In person, Both; required) and Where (text field, required)
  4. Your skills that relate to the idea (text area, required)
  5. Money you can put in, in dollars (number, required) and Hours per week (number, required)
  6. Your drive: why you want this, and something you kept going on when it got hard (text area, required)
  7. Optional: Team size (default "Solo") and Plan length (default "4 weeks")
- A "Start the council" button that stays disabled until every required field is filled. Under the button, list which required fields are still empty.
- When pressed, send the answers to the AI as one plain message written in full sentences. If "Who your customers are" is blank, end the message with "I don't know who my customers are."

Screen 2 — Conversation
- Show the AI's replies in a clean chat layout with a text box and Send button.
- When the AI shows a summary and asks to confirm, show a quick button "Yes, that's correct" next to the text box.

Screen 3 — The council (Round 1)
- When a reply contains the five advisor headings (First Principles Thinker, Market Scout, Operator, Mentor, Skeptic), show each advisor as its own card in that order, with the advisor's name as the card title and the bold field labels kept.
- Show "(assumed)", "unclear" and "(suggested, not confirmed)" as small coloured tags so they stand out. List the source links under the Market Scout card.
- Each card has an "Ask this advisor" button that opens a small text box; send the question as "Question for the [advisor name]: [question]" and show the answer under that card.
- Under the five cards, one large button "Continue to the Chair's verdict" that sends "Continue".

Screen 4 — The verdict (Round 2)
- Show the Chair's reply in its own card, separate from the advisors.
- At the top: a large verdict badge (green for Go, amber for Change it, red for Don't) with the confidence percentage.
- A diagram of three overlapping circles labelled Market, Skill and Drive, each coloured from the fit test: green = pass, amber = weak, grey = unclear.
- The minority report in its own box.
- The focus list as a checklist, with each action's deadline date shown next to it. Ticks are saved in the browser's local storage so they are still there when the user returns on the same device.
- Then the remaining headings (Ignore for now, Starting plan, Skill gaps, Targets, Demand test, Stop rule) as clear sections, with Targets shown as two columns: realistic and stretch.
- A "Download my plan" button that saves the verdict, fit test, focus list with dates, starting plan, skill gaps, targets, demand test and stop rule as a .txt file.

Buttons after the verdict
- "Change my idea": go back to the form with the earlier answers kept; submitting again re-runs the council.
- "I'm back with results": opens a text box; send "I'm back after my first milestone. Here are my results: [text]".
- "Finish": sends "Finish with a summary."

Design
- Clean, readable and mobile-friendly. One main action per screen. Plain language, no jargon. Large, clearly labelled buttons.

---

Follow-up Build requests made after testing (Cycle 5), in order:

1. "The app gets 429 RESOURCE_EXHAUSTED errors on the free tier. Do not add billing or ask for a paid key. Switch every Gemini call in the app to the free-tier Gemini Flash model with the highest free request limit (a Flash or Flash-Lite model). Keep Google Search grounding on, and keep the System Instructions exactly as they are. If a call still fails with a quota error, wait 20 seconds and retry once automatically before showing the error. Also fix the message built from the form: it shows double full stops ("Marketplace.. I plan"); do not add a full stop when the user's answer already ends with one. When you finish, tell me the exact model name you switched to."

2. "Still getting the free-tier limit error on the very first message, even with gemini-3.1-flash-lite. Please do three things. 1) Read the full 429 error from the server log and tell me exactly which quota was exceeded: the quota metric name, the model, and whether the limit is per minute or per day. 2) If the exceeded quota is for Google Search grounding, retry that same call once without grounding instead of failing, and add this sentence to the end of the message sent to the model: "Live search is unavailable for this reply; mark any market fact you cannot confirm as unclear." Show a small note in the app above that reply saying "Live search was unavailable for this answer." 3) Do not add billing or a paid key, and keep the System Instructions exactly as they are."

3. "Cycle 5 test results show three problems. Fix them without adding billing or a paid key, and keep the System Instructions exactly as they are. 1) Dates are wrong: the plan used deadlines of Oct 25 to 27 and Nov 15, but today is in December 2026. Add one hidden line at the start of every message sent to the model with today's date in the user's local time zone, for example "Today's date is Saturday, December 5, 2026." Do not show this line in the chat. 2) Model: use gemini-4-hydrogen, the model the System Instructions were tested on, for every call. Only if that model's own free quota is exceeded, fall back to gemini-3.1-flash-lite. Keep the existing Google Search fallback (retry without search and show the note). If a reply came from the fallback model, show a small note under it saying "Answered by the backup model." 3) Display: leftover formatting is showing on the verdict screen. A focus-list checkbox reads "(Next 7 days):**", the starting plan shows "(4 weeks):**", and a skill gap shows "*Authentication:*". Strip leftover asterisks and heading fragments, and never turn a heading line into a checklist item."
