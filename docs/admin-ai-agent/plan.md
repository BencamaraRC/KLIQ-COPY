# Avery in admin: research and build plan

Status: research draft for Ben, 9 Dec 2026. Nothing has been built or changed in any repo.
Scope: the coach-facing AI agent inside KLIQ admin. It answers "how do I" and onboarding questions and takes over from ticketing. It is text first with mic dictation, and animated walkthroughs come later. It hands off to a person when it should, writes what it learns back to the knowledge graph, and is checked by a second agent that counts how often it is wrong.

This plan is also step 3 of the `kliq-knowledge` build order ("Avery hand-off"). That step says to write the plan first and change nothing in RCWL-ML-API without Ben's yes.

---

## 1. What we already have (from reading the repos)

| Piece | Where | What it gives us | What it lacks |
|---|---|---|---|
| **Knowledge graph** | `RemoteCoach/kliq-knowledge` | 48 typed, sourced facts with a status. 16 questions linked to the facts that answer them. `conflicts.md`. A generated `outputs/avery-context.md` (only Avery-safe facts), `graph.json` and a 3D viewer. The rules are already written: no source, no answer; tickets go to the KLIQ database and the Talent Tickets Slack channel; the 8% model goes to a person. | No runtime link to Avery yet. `seen` is 0 on every question. No feedback loop writes into it. |
| **Avery support bot** | RCWL-ML-API `POST /ask-av-ai` (`src/bll/av_ai_service.py`), on RELEASE-DEV and RELEASE-QA | Streams NDJSON to admin. Its knowledge is 86 cleaned files (Victoria onboarding transcripts, site crawls, FAQ, support emails). | Runs on the deprecated OpenAI Assistants API. The knowledge is baked into the image and does not come from kliq-knowledge. It does not know which coach is asking. Its fallback is a canned "raise a ticket" message, with no ticket actually created. No auth on the endpoint. |
| **Per-coach RAG chat ("companion" / AI twin)** | RCWL-ML-API `/chat-with-ai-companion` (`src/bll/chat_service.py`), on RELEASE-QA, not on PROD | Qdrant retrieval filtered by `application_id`. Per-coach source flags from `ai_twins`. Restricted topics. Returns `sources[]`. Stateless history (last 20 turns). | It is for a coach's clients, not for coaches asking about KLIQ. Text only. |
| **Speech to text** | RCWL-ML-API companion: `whisper-1` in `src/services/file_extractor.py` | Proves the audio path for uploaded mp3/wav. | Only used for ingestion. No voice notes in chat, no TTS, no realtime. |
| **Old Avery repo** | `RemoteCoach/RCWL-KLIQ-AVERY` | A tool registry pattern, a benchmark harness (`server/evaluate_performance.py`), a JWT-cookie auth pattern, and a widget that opens on the admin Help button. Also the onboarding funnel events (`self_serve_completed_*`, `completed_design`, `creates_program`, ...). | It is a separate analytics bot (Stripe, BigQuery, YouTube). kliq-knowledge already says it is probably redundant. Do not build on its code. Reuse the ideas only. |
| **Ticket history** | RCWL-ML-API `src/data/learning/Latest Talent Ticket.json` | 1,108 real coach tickets (subject, description, message). | Not linked to questions or facts yet (kliq-knowledge step 2). |
| **Ticket system** | RCWL-CMS (Laravel admin, `PROD-RELEASE-10.7`) | `support_tickets` with types, priorities and statuses (Open and Closed only), attachments and a chat thread per ticket (`support_ticket_chat_messages`). On create, `SupportTicketRepository::store` suggests the top 5 FAQs (Weaviate) and fires `TicketCreated`. `TicketEventSubscriber` posts to Slack through the incoming webhook `SUPPORT_TICKET_SLACK_NOTIFY` (Talent Tickets) and emails `support_ticket_handler_emails`. | Avery can't open a ticket. No Jira. Staff replies are not sent to Slack. |
| **Avery in admin today** | RCWL-CMS `resources/js/modules/avery/Avery.jsx`, mounted on `#avery-block` in the footer of every page; feature flag `application_feature_setups.enable_avery` | The browser calls ML-API `/ask-av-ai` directly, then saves each question and answer to the CMS `support_chat` table (`/support-chat/store`). | The browser talks to ML-API with no auth. The chat log has no facts cited, no feedback and no outcome. |
| **Coach context** | RCWL-CMS `application_setup_guides` (completed_name, logo, theme, stripe_connect, subscription, workout_program, ecourse and more), `applications.self_serve_product_id` (plan), `application_subscriptions`, `application_feature_setups` | Everything Avery needs to know where a coach is in onboarding and what she can use | Not exposed to ML-API |
| **FAQ search** | RCWL-CMS `faqs` table synced to Weaviate | A second, older knowledge source | Overlaps kliq-knowledge. It should be generated from kliq-knowledge (its step 4), not kept separately. |
| **RCWL-API** | `RemoteCoach/RCWL-API` (`main` is a 2022 starter; the live code is on `PROD-RELEASE-10.5`) | Bot-token Slack posts for ops alerts; JWT guards. | Not where tickets live. |
| **Jira** | Project RCSAS (KLIQ SAS), Ben's accountId known | Prior work: RCSAS-3706 (Support GPT agent spike), RCSAS-3777 (Admin AI Assistance prod), RCSAS-4238 / 4256 (AI avatar companion), RCSAS-3733 (tickets take too long). | Nothing ties AI gaps to Jira today. |

(The RCWL-CMS rows were read through the GitHub API, read-only, by a research agent in this session.)

**Conclusion.** Don't start a new bot. Build one Avery in RCWL-ML-API that reads only from kliq-knowledge, knows which coach is asking, and replaces both `/ask-av-ai` and the canned "raise a ticket" reply. Reuse the companion's Qdrant, `sources[]` and history patterns. Leave the companion for clients as it is.

---

## 2. The experience (best in class, not a ticket form)

The Help button in admin opens Avery as a side panel, not a page and not a form. **Baseline is text first (Ben, 9 Dec).** The coach types, or taps the mic to dictate. Avery always replies in text. There are no voice calls, Avery never speaks, and it never phones a coach.

**What Avery does in each turn, in this order:**

1. **Knows who is asking.** It knows the coach's name, Space, plan, onboarding progress (`application_setup_guides`) and the page she is on in admin. So "how do I add a programme?" is answered for her plan and the page she is looking at.
2. **Answers from facts only, and shows them.** Every answer carries small source chips (fact ids such as `space-themes`). Status labels are honest: live facts as current; `qa` as "being tested, not live yet" (coaches only); `decided` as "coming soon".
3. **Shows, not just tells.** Short answers have numbered steps and a deep link ("Open Design > Themes"). Where a step-by-step flow helps, Avery adds an animated walkthrough (section 2a).
4. **Asks one clarifying question** when the question is ambiguous, instead of guessing.
5. **Offers next steps.** After an answer, it suggests up to three follow-ups taken from her unfinished onboarding steps, so the panel guides onboarding rather than waiting to be asked.
6. **Lets the coach rate the answer**: thumbs up or down, plus "This didn't solve it", which goes straight to the hand-off (section 3).

**Best-in-class text basics (phase 1 acceptance):**

- The first words stream in under 1.5 seconds. A visible "checking KLIQ's guides" step shows while it searches.
- The conversation is kept per coach. She can close the panel, change page and carry on, and see past conversations.
- Every reply fits on screen: no more than 5 steps, plain words, British spelling, no em dashes, and the tone-of-voice rules.
- One tap copies any answer or set of steps.
- Errors are honest. If Avery is down, the panel offers "Raise a ticket" straight away instead of failing silently.
- It is accessible: keyboard only, screen reader labels, respects reduced motion.

**Mic (dictation, not voice chat).** The coach holds the mic and speaks. The audio is transcribed (Whisper is already in RCWL-ML-API), and the text appears in the input box for her to check and send. The audio is not kept unless she attaches it to a ticket. Live voice conversation is out of scope until the text baseline passes its evals. If it comes later, it reuses the same agent through a speech-to-text and text-to-speech pipeline, so the rules don't change.

### 2a. Animated walkthroughs (a skill, used only where it helps)

For "how do I" questions with three or more steps in the admin UI, Avery can show an animated walkthrough instead of a wall of text. Ben's reference is benji.org/stageshow. This environment's network blocked that site, so this design is from the brief and needs checking against Stageshow before build.

- **What the coach sees.** A small animated flow in the panel: each step is a mini frame of the admin screen with the cursor moving to the right button and a one-line caption, playing in sequence. She can pause it, step through it, or loop it.
- **"Show me in my window".** The same steps are played over her real admin page: it highlights the actual button, waits for her click, then moves to the next step. Pendo is already loaded in admin and does guided overlays, so check whether its guides API can drive this before building an overlay of our own.
- **Copy.** "Copy steps" copies the numbered steps as text. "Copy flow" copies the diagram as an image or SVG, so she can paste it into her own notes or share it with a team member.
- **How it is generated.** Avery never draws pixels. It outputs a small, validated JSON spec (steps of page, element, action and caption) through a tool with a strict schema. A React component in the CMS renders it. The elements come from a registry of known admin elements (stable `data-avery` ids added to key buttons), so Avery can't point at something that doesn't exist. Each flow is grounded in a `flow` or `feature` fact in kliq-knowledge. With no fact, there is no walkthrough.
- **When it is used.** The walkthrough skill (its instructions plus the `show_walkthrough` tool) is injected only when the question is a how-to and a matching flow exists in the registry. Otherwise Avery doesn't see it, which keeps answers short and the prompt cheap.
- **Reuse.** Approved walkthroughs are cached by question and fact version, so the same question plays the same flow instantly, and the monitor agent can check them once instead of every time.

---

### 2b. Beyond KLIQ help: business help, and what goes in MCP (later, not baseline)

Once the baseline is trusted, Avery can help a coach with her business (pricing her offers, writing a sales page, planning content, following up with clients), not only with KLIQ. Recommended shape:

- **Two modes with different rules, in one panel.** *KLIQ help* stays strict: facts only, sources shown, hand off when unsure. *Business help* is advice. It is labelled as advice and may use general knowledge and her own KLIQ data, but it never states a KLIQ price, fee or feature from general knowledge. Any KLIQ claim still has to come from a fact. This needs Ben's decision recorded as a rule in kliq-knowledge, because today `avery-kb-rule` says "no source, no answer" for everything.
- **What stays inside KLIQ (Avery in admin):** support, onboarding, walkthroughs, tickets and gaps, anything that reads or changes her account, and anything about money. These need her admin session, our guardrails and our audit trail.
- **What moves to MCP (the KLIQ MCP connector, RCSAS-4287):** the KLIQ actions and data a coach would use from Claude or ChatGPT: her stats, her clients and bookings, drafting content into her Space, and the client-safe facts (the same source as llms.txt, kliq-knowledge step 6). Avery in admin calls the same tools internally, so there is one tool layer and it is never built twice. Business help is where MCP shines: she can do it in the assistant she already uses, while KLIQ stays the system of record.
- **Bring it into her KLIQ app?** Not yet. The walkthrough component could later help a coach onboard her own clients in her app (for example, "how to book your first session"), but only after admin Avery is proven. Revisit after phase 3.

## 3. Hand-off to a person: the human-read ticket

Today the only exit is a canned line. Best in class means the hand-off is part of the conversation, not a dead end.

**Avery opens a human-read ticket when any of these is true:**

- No Avery-safe fact answers the question (the "no source, no answer" rule).
- The topic must go to a person: the 8% model, money or billing changes, refunds, anything in an open conflict, and health wording edge cases.
- The coach asks for a person ("talk to someone", "this isn't working").
- She is frustrated: two thumbs down in a row, or repeated rephrasing of the same question.
- It is a bug or an account problem that only staff can fix (payments failing, an app build stuck, a login problem).

**How the hand-off works:**

1. Avery says plainly that a person will pick this up and roughly when. She doesn't have to retype anything.
2. Avery writes the ticket for her. She sees a short summary she can edit before sending: what she asked, what she was trying to do, what Avery tried, the page she was on, and her plan. The full transcript and any voice note audio are attached.
3. The ticket is created by calling the existing CMS ticket store (`SupportTicketRepository::store`), so `TicketCreated` fires and the Slack post to **Talent Tickets** and the staff emails happen exactly as now. The team works it in the same admin screens. The rule `support-tickets` stays true: no new helpdesk tool and no support email. Two small CMS additions: a `source = avery` column with the conversation id, and an "In progress" status (requested before in RCSAS-1445).
4. When staff reply (`TicketAdminResponded`), the reply appears in the same Avery thread as well as in the ticket, so the conversation carries on in one place. Staff replies also feed the knowledge write-back (section 5).
5. Each ticket is tagged with a type so it routes to the right place:
   - **how-to**: a person answers.
   - **bug**: engineering.
   - **gap**: we don't have it. Also goes to Jira (section 4).
   - **account**: billing or ops.

---

## 4. Gaps: Slack plus Jira, built by Claude Code

When a question can't be answered because **the product can't do it** (not because the facts are missing), the gap goes to three places:

1. **Slack, Talent Tickets.** The same post as any ticket, tagged `gap`.
2. **Jira.** A ticket in **RCSAS**, **assigned to Ben**, labels `avery-gap` and `needs-review`. Description:
   - the coach's words (anonymised to the Space name)
   - how many coaches have asked (from `seen`)
   - the related fact ids
   - Avery's guess at what would need building
   - a "Build brief" section written so a Claude Code session can pick it up directly

   One Jira ticket per gap, not per ask. Repeat asks add a comment and raise the count, so Ben's queue doesn't flood.
3. **kliq-knowledge.** A question file is created or updated (see section 5).

**The build loop:** Ben moves the Jira ticket to "Approved to build". The brief goes to Claude Code, which builds it in the right repo as a PR. When it is merged and deployed, the feature fact in kliq-knowledge moves to `qa`, then `live`. From then on Avery can answer the question, and the question's next asks are answered rather than ticketed.

---

## 5. Keeping the knowledge graph up to date

Avery reads from the graph and also writes back to it. The repo rules stay intact: Claude Code edits via PR, Ben approves money and rules, and validate and build run before every commit.

| Event in Avery | What changes in kliq-knowledge | How |
|---|---|---|
| A question is answered | `seen` +1 on the matching question, `sources_seen` gains `avery` | Nightly batch PR (feature-safe, may merge on a passing validator) |
| A question matches no existing question file | A new `questions/q-*.md` with the real wording and the facts it maps to (or none) | Same nightly PR |
| Unanswerable because a fact is missing | The question is marked as a gap with no `answers_from`. It shows in the stuck report. | Same nightly PR |
| A staff member answers a ticket | A **proposed new fact** drafted from the staff reply, status `unknown` until a person confirms it | Separate PR for review. Money, rule and health facts always wait for Ben. |
| Avery's answer is contradicted by staff, or by a later fact | A row in `conflicts.md` | PR for Ben |
| A Jira gap is built and deployed | The feature fact's status moves to `qa`, then `live` | PR from the Claude Code session that built it |

**Hand-off into Avery's runtime.** `outputs/avery-context.md` and `graph.json` are synced into Qdrant as a KLIQ platform source with no `application_id`, kept apart from per-coach content. This replaces `src/data/cleaned/` as Avery's knowledge. The sync runs whenever kliq-knowledge `main` changes, so a merged fact is live in Avery within minutes. The older text in `src/data/cleaned/` and the 1,108 tickets are used only as evidence for the question sweep (step 2) and the eval set, never as answers.

---

## 6. The monitor agent: how often Avery is wrong

This is a second agent whose only job is to judge Avery. It never talks to coaches.

**What it counts on every conversation:**

| Measure | Definition | Source |
|---|---|---|
| **Wrong answer rate** (headline) | Answers judged incorrect or unsupported by the cited facts | Judge model against the cited fact text, plus staff corrections |
| Unsupported claim rate | Any sentence not backed by a cited Avery-safe fact | Judge model |
| Status leak | A `qa`, `decided` or non-live fact presented as current, or a price that isn't live quoted | Rule check against fact status (deterministic, no model) |
| Should have handed off | It answered when the rules say hand to a person (8%, open conflict, health) | Rule check plus judge |
| Over hand-off | It opened a ticket when a live fact answered the question | Judge against the graph |
| Coach signal | Thumbs down, "didn't solve it", the same question asked again within 10 minutes, or a ticket opened after an answer | Events |
| Resolution rate | Conversations closed without a ticket and without a repeat ask within 7 days | Events |

**How it works:**

- **Real time, cheap rules.** Status leaks and pricing leaks are checked before the answer is sent. If one is found, the answer is replaced with a hand-off. This is a guardrail, not just a metric.
- **Nightly judge.** A judge model scores the day's conversations against the cited facts and the rules. It runs on a sample plus every conversation with a negative signal. Each verdict carries a short reason.
- **Fixed eval set.** About 200 real questions taken from the 1,108 historical tickets and the kliq-knowledge questions, each with its expected fact ids or "hand off". It runs on every change to Avery's prompt, model or knowledge. A drop in score blocks the deploy.
- **Weekly report to Ben**, in Slack and as part of the kliq-knowledge stuck report:
  - wrong rate, with the trend
  - the top 10 wrong answers, with the fact that should have been used
  - the top gaps
  - hand-off rate
  - cost per conversation

  The alert threshold is a wrong-answer rate above 2% in any day, which posts straight away.
- **Every wrong answer becomes work.** Missing or wrong facts become a kliq-knowledge PR. Prompt or retrieval faults become an RCSAS Jira ticket assigned to Ben.

---

## 7. Architecture

```
KLIQ admin (RCWL-CMS, #avery-block, behind enable_avery)
  Avery panel: text | mic dictation | walkthroughs
        |
        |  CMS session -> CMS proxy route -> short-lived signed token (application_id, user_id)
        |  The browser never calls ML-API directly again
        v
RCWL-ML-API  /avery/*  (Flask, streaming NDJSON as today)
  - Context: coach, plan, onboarding progress, current page
  - Retrieval: Qdrant, KLIQ platform source (from kliq-knowledge) + safe-fact filter
  - Agent loop with tools:
      search_knowledge(query)          -> facts with status and ids
      get_coach_context()              -> plan, application_setup_guides, page
      open_ticket(type, summary, ...)  -> CMS ticket store -> TicketCreated -> Talent Tickets
      raise_gap(...)                   -> also Jira RCSAS, assigned Ben, deduplicated
      link_to(admin_page)              -> deep link in the answer
  - Guardrail: status and pricing leak check before send
  - Logs every turn: question, facts cited, answer, hand-off, signals
        |
        +--> extend CMS support_chat into conversations + turns (facts cited, hand-off, feedback)
        +--> nightly: write-back PR to kliq-knowledge; monitor agent; eval set
Mic: browser audio -> Whisper -> text in the input box -> same text turn
Walkthroughs: show_walkthrough(JSON spec) -> CMS React renderer / in-window overlay
```

**Model choice.** Avery is currently OpenAI (`gpt-4o`, Assistants API, which is deprecated). There is already an open RCSAS-4229 "AI Agents | AWS Bedrock". This is Ben's decision, not one to make inside the build. My recommendation:

- **Avery and the monitor's judge:** move to Claude (`claude-opus-5-5`). This is the model the Claude API guidance defaults to; going cheaper is an explicit cost call for Ben. Claude supports tool use with strict schemas, prompt caching (so the graph context costs little per turn) and citations against the fact text. Bedrock or the Anthropic API both work, which fits RCSAS-4229.
- **If the team prefers to stay on OpenAI**, the plan is identical except the model. Either way, move off the Assistants API: it is deprecated, and it hides the conversation in OpenAI threads where the monitor can't see it.
- **Mic:** Whisper for dictation (it is already in the code). No TTS or live voice in the baseline.

**Security fixes this work needs** (found in RCWL-ML-API):

- No endpoint checks auth, and `application_id` from the request body is trusted.
- An Apify token and a Google token are committed in source (`src/configuration.ini`, `src/mcp/*_search_mcp.py`). Rotate them.
- Live-looking Slack tokens, webhook URLs, DB and Redis passwords and JWT secrets are committed in RCWL-API (`.env.example`, `config/env/*.env`) and RCWL-CMS (`config/services.php` defaults, `.env.example`). Rotate them.
- `ErrorMessageType.ApplicationIdRequired` is missing from `lib/enums.py`, so a request without an application_id returns a 500 instead of a 400.

---

## 8. Phases

| Phase | What ships | Done when |
|---|---|---|
| **0. Decisions** | Ben answers section 9 | Decisions recorded in kliq-knowledge as decision facts |
| **1. Grounded text Avery (the baseline)** | Text plus mic dictation, CMS proxy and auth, coach context, Qdrant KLIQ source from kliq-knowledge, source chips, deep links, conversation logging, status-leak guardrail. Replaces `/ask-av-ai`. | Eval set at least 90% correct, 0 status leaks. On QA admin. |
| **2. Hand-off and gaps** | `open_ticket` into the admin ticket system plus Talent Tickets; `raise_gap` into Jira RCSAS assigned to Ben, deduplicated; staff replies show in the thread | A test gap appears in Slack and Jira once, and its count rises on a repeat |
| **3. Knowledge write-back and monitor** | Nightly kliq-knowledge PR (`seen`, new questions, gaps); proposed facts from staff replies; monitor agent with weekly report and daily alert | `seen` is non-zero, the stuck report is populated, and the first weekly report reaches Ben |
| **4. Walkthroughs** | `show_walkthrough` skill and tool, the element registry (`data-avery` ids), the panel animation, "Show me in my window" (Pendo or our own overlay), copy steps and copy flow | The top 10 how-to questions each have a walkthrough grounded in a fact, and the monitor agent passes them |
| **Later** | Business-help mode, shared MCP tool layer, live voice, walkthroughs in the coach's own app | Decided after phase 3 results |

Phases 1 and 2 can be built in parallel once phase 0 is done. Each phase is one or more PRs into RELEASE-QA (RCWL-ML-API) and the admin repo. Nothing goes to production without Ben.

---

## 9. Decisions Ben needs to make

1. **CMS changes.** Phases 1 and 2 change RCWL-CMS: the proxy route, ticket creation from Avery, a `source` column, an "In progress" status, and extending `support_chat`. OK to plan PRs there?
2. **Model.** Move Avery and the judge to Claude (recommended, Opus 5.5 by default), or stay on OpenAI and move off the Assistants API?
3. **Jira.** RCSAS, assigned to Ben, labels `avery-gap` and `needs-review`, and a status "Approved to build". Is that the right project and workflow, or should it be a separate board?
4. **Write-back.** Nightly kliq-knowledge PRs for `seen` counts and new questions merge on a passing validator (feature-safe, as the repo rules allow), while proposed facts always wait for review. Agreed?
5. **Wrong-answer alert threshold.** Is 2% a day right?
6. **Business-help mode.** Agree the two-mode rule (strict KLIQ help, labelled business advice) before it is built, and record it in kliq-knowledge.
7. **Name in admin.** kliq-knowledge tone of voice says "your assistant", not "AI twin", for the coach's own assistant. Is "Avery" right for KLIQ's support agent in admin?
8. **Walkthroughs.** Use Pendo guides for "Show me in my window", or build our own overlay? Allow benji.org in this environment's network settings so Stageshow can be checked.

## 10. Sources read

- `RemoteCoach/kliq-knowledge` main: CLAUDE.md, schema, facts, questions, conflicts, outputs
- `RemoteCoach/RCWL-ML-API`: RELEASE-DEV, RELEASE-QA, companion, mcp and av-ai-chat branches
- `RemoteCoach/RCWL-KLIQ-AVERY` main
- `RemoteCoach/RCWL-ML` (not relevant)
- `RemoteCoach/RCWL-API` main and `PROD-RELEASE-10.5`
- `RemoteCoach/RCWL-CMS` `PROD-RELEASE-10.7` (read only, via the GitHub API)
- Jira RCSAS: 3706, 3777, 3733, 4229, 4238, 4256, 4287
- Slack channel search
