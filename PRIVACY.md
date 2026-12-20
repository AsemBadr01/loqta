# Loqta privacy note

Short version: the Loqta server keeps nothing about you. Your profile stays with your own AI.

## What passes through the server

- **Your job search profile**, sent by your AI with each call that needs it: target roles, skills, years of experience, countries, education, languages and similar settings. It is used to answer that one call and is not saved.
- **Job text your AI read**, such as a job page or a post, sent to be turned into job records. It is not saved.
- **Your API key**, in the request header, to check you have access.

## What the server never receives

- Your email address or phone number. The profile has no field for them. Drafts come back with placeholders such as `{{email}}`, and your AI fills them in on your side.
- Your passwords or logins to any site. The server never browses or logs in anywhere.

## What the server keeps

- **No profiles, job text, drafts or answers.** Nothing from a call is written anywhere.
- **No request logs.** Logging is off; if it is ever turned on to follow errors, only the type of error is recorded, never what you sent.
- **A daily request count per key**: today's date and a number, stored under a short code made from your key's hash. It enforces the daily limit, and it cannot be turned back into your key.
- Only hashes of API keys, never the keys themselves.

## Others involved

- **Cloudflare** runs the server and sees visitors' IP addresses as part of running it, under its own privacy policy.
- **Your AI assistant** (for example Claude) keeps your profile and history, under that assistant's own privacy terms.
- **GitHub issues are public.** If you report a problem, leave out personal details; the skill tells your AI to remove them before you post.

## Questions

Ask on [LinkedIn](https://www.linkedin.com/in/assem-badr/) or open an issue on this repository.

This note describes how Loqta is built. It is not legal advice.
