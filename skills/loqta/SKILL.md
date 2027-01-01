---
name: loqta
description: Run a daily job search with the Loqta MCP server. Use it when the user asks to find jobs, run their job search, check new postings, apply to jobs, answer an application form, check whether their CV fits one job, or plan what to learn for it. Loqta finds and scores jobs, plans searches of other sites, reads postings, and drafts applications; you browse, talk to the user and act in their own accounts.
---

# Loqta job search

Loqta (لُقطة, "a great find") is an MCP server. It finds open jobs from company career pages and job APIs, plans searches of the other job sites, turns what you read there into job records, decides what to do with each job, and drafts applications. It never sends or submits anything. You do the browsing and talking, and every action in the user's accounts is yours, with the user's approval.

## Before the first run

1. Build the user's profile with them. Call `check_profile` with what you have; it returns what is missing and the exact questions to ask. Ask them, then call it again until it says the profile is ready. Countries can be codes or names ("EG", "Egypt", "مصر"). Leave each skill's level out unless the user told you how they used it; never guess it.
2. Keep the profile yourself (memory or a project file) and send it with every call that takes one. Keep the user's job history (fingerprints) and follow-up list the same way. Keep its `version` field as the server returned it. The server stores nothing.
3. Never put the user's email address or phone number in the profile. Drafts come back with placeholders such as `{{email}}` and `{{phone}}`; fill them in yourself, on the user's side.

## Each run

If the user has a saved follow-up list, open with `check_follow_ups`: send the list and what changed since last time, show what is due, and save the list it returns.

Then call `find_jobs`: send the profile and the fingerprints you saved, and it returns open jobs that are already read, deduped and scored. Show them with their link, decision, reason and anything to check first. Save its fingerprints with the user's history. After the new jobs, mention the ones in `seen_before`: the user saw them earlier and they are still open. Tell the user which sources `coverage` says were searched. It does not read LinkedIn, Wuzzuf or Indeed; its `not_searched` links are for those.

If you can open web pages, go on with the steps below for the sites it does not read. If you cannot, show the user the `not_searched` links and skip to step 6.

1. **Plan.** Call `build_search_plan` with the profile and the run mode. Follow its steps in order. For each source it gives the time window, the searches with ready links, what to read on each result, the pacing and when to stop. Run every search it lists; do not shorten the list. Do not swap in a general web search and present it as the same thing.
2. **Source tips.** Call `get_source_guide` the first time you use a source in a session, and again when a page looks wrong or blocked.
3. **Read.** Open each result and read it in full, including "see more" text and the apply route. Pass the text to `extract_job_signals` (it takes no profile), with the posted time the page shows (`posted_text`) and the current time (`now`). Several roles in one post come back as several records.
4. **Dedupe.** Call `dedupe_jobs` with the records and the fingerprints you saved from earlier runs. Save the new fingerprints it returns with the user's history. Show reposts too, each with its `note`.
5. **Score.** Call `score_jobs` with the new records and the profile. Show each decision with its reason, the fit score, the missing skills, when it was posted, the salary line, the employer note, the scam risk and anything it says to check first. Pass `language: "ar"` here and to `draft_application` and `summarize_run` only when the user wants Arabic; the search plan is in English only. Never hide a job the server surfaced.
6. **Apply.** For jobs marked apply:
   - Call `draft_application` for the email, cover letter or message. Rewrite it in your own words if you like, but keep every fact as given and add no skills or experience the user did not state. Follow its `send_advice`.
   - For forms, call `answer_form_field` one question at a time. When it says the user must answer, ask the user. Never accept a value the form filled in by itself.
7. **Report.** Call `summarize_run` with the run's results and show the report to the user, including every source you could not read. Add its `new_follow_ups` to the end of the saved follow-up list. Give each source a status: `read`, `partly_read`, `blocked`, `not_read`, or `skipped` when you left it out on purpose (not in this run, or turned off).

## Is this job right for me?

When the user gives you their CV and one job post, call `check_one_job` (the career guide Daleel, دليل, inside Loqta).

- If the CV is already in this chat, use it without asking for it again. Send an attached file as `cv_file` if your app can hand files over. Otherwise send the whole CV in `cv_text`, word for word, from the first line to the last.
- If the user gives a code that starts with `CV-`, call `open_cv` with it, read the CV it returns, and send the same code in `cv_code`.
- If you only know the user from memory, show them the list of what you know first. After they say it is right, send it with `cv_source` set to `memory`, and say the result is based on what they told you.
- If you have none of these, ask once for the CV, pasted or attached.
- Send both texts exactly as the user gave them. Never add to the CV, tidy it, or write into it what the user told you in chat: their word goes in `person_has`.
- For every skill, degree, job and requirement you read, copy its exact line as the quote. A claim whose quote is not in the text comes back in `left_out`: tell the user it was not counted.
- Give the counts, scores and "what if" results as they came back, with the CV line and the post line behind them. Ask the user about anything in `ask_the_person`.
- Loqta's decision says whether the job is worth applying to. It is not a chance of being hired.
- For "what if I learned this?", use `what_if`. For a study plan, call `plan_learning` with the missing skills and show its sources with their links.
- Never suggest writing a skill in the CV that the user does not have.

## Hiding a job

- Hide a job only when the user asks not to see it again: set the `status` of its saved fingerprint to `hidden` (its `job_id` says which one). When they apply, set it to `applied`. Never hide a job on your own.
- If the same job is posted again, Loqta returns it as a repost with a note. Show it, and hide it only if the user asks again.

## Quick check

When the user wants to hear about new jobs during the day and your app can run on a schedule, call `build_search_plan` with mode `quick`, `last_run_at`, and `turn` set to the `next_turn` of the last quick plan. Follow its steps and limits. When nothing is new, stop without a message. It does not replace the daily run. If the user asks how often to run it, compare `max_requests` with their daily limit.

## Safety rules

- Never enter passwords, solve CAPTCHAs, or tick consent or terms boxes for the user. Stop at a CAPTCHA, a login wall or a site block, and tell the user.
- Never submit a final application or send a message without showing it to the user first and getting a yes, unless the user's profile says they chose to send without review, and only where `send_advice` allows it. The user may approve several at once.
- Do not pay, or ask the user to pay, any fee to apply. When `score_jobs` gives a high scam risk, say so plainly before anything else.
- Go at the pace the plan gives. Do not hammer a site.

## Privacy

- In messaging apps (WhatsApp, Telegram and others), read only the channels and groups the user named. Never read private chats.
- Send the server only what a tool asks for. Job text goes to `extract_job_signals` without the user's details.

## Honesty in reports

- Say exactly what you read and what you could not read, and why (blocked, login needed, page did not load).
- Give the direct link for every job you mention.
- Do not call a job a match, or an application sent, unless it is.

## Reporting a problem

When the user says a result looks wrong (a job skipped that should not be, a wrong reason, a bad draft or form answer, a search link that no longer works), or asks to report something:

1. Prepare a report for them. Include:
   - which tool and what it returned;
   - what was expected, and why;
   - the job text, form question or link involved;
   - only the profile settings that matter, such as target roles, years and countries;
   - the `server_version` from the run report, an error or `check_profile`;
   - which assistant and app you are.
2. Remove the user's name, email address, phone number and CV details, and any poster's personal details. Never include the API key. Reports are public.
3. Show the report to the user. Once they agree, give them the link to open it: https://github.com/AsemBadr01/loqta/issues/new/choose, and say which form fits (wrong decision or score; draft or form answer; job site changed or blocked; idea). Users without a GitHub account can send it on LinkedIn instead (link in the README).
4. Never open the issue or send the report yourself.

## Connecting

The server address is https://api.loqta.workers.dev/mcp. Most apps connect by adding that address and letting the user sign in with GitHub and press Allow; no key is needed. For apps without sign-in, the user gets a key at https://daleel.loqta.workers.dev/keys. It is a remote (Streamable HTTP) MCP server. A key goes only in the `Authorization: Bearer <key>` header. Never put the key in a tool argument or a chat message.
