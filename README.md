# Loqta (لُقطة)

In Egypt a *loqta* is a great find you shouldn't miss. Loqta is a job search helper for AI assistants: an MCP server that finds open jobs, plans a daily search of the big job sites, reads postings, decides which jobs to apply to, surface or skip (and says why), and drafts applications. Your own AI does the browsing and talking, and nothing is sent or submitted without you.

This repository holds only the thin client skill that tells your AI how to use the server. The server itself is private.

## How it works

- **Your AI** builds your profile with you, opens job sites, reads postings, and shows you everything before it is sent.
- **The Loqta server** finds open jobs on company career pages, Jooble and Adzuna and scores them for your profile. For LinkedIn, Wuzzuf, Indeed and other sites it returns the search plan with ready links, structured job records, a decision with a reason for each job, a scam risk check, application drafts and form answers.
- **Daleel, the career guide, is built in.** Give your AI your CV and one job post and ask "am I ready for this job?". It shows which requirements your CV proves, with the line behind each one, what changes if you learn a missing skill, and a learning plan with free sources.
- **The server never sends or submits anything**, and never logs in anywhere for you.

Any role works: 24 built-in role families, plus "other" for any field you describe.

## Privacy

- The server stores nothing about your job search. Your profile stays with your AI and is sent with each call.
- If you sign in with GitHub (for a key or to connect an app), the server keeps only your numeric GitHub account id and hashes of your key and app tokens (never your email, name or username). You can delete all of it yourself.
- The profile has no email or phone field. Drafts come back with placeholders that your AI fills in on your side.
- When you ask for a check of one job, your CV passes through the server. Contact details are taken out first, and nothing is saved. Only if you ask Daleel's website for a chat code is an encrypted copy kept, and it is deleted within 15 minutes.
- Request bodies are never logged.

The full note is in [PRIVACY.md](PRIVACY.md). To report a security problem, see [SECURITY.md](SECURITY.md).

## Use it

**Just search:** open https://daleel.loqta.workers.dev/?lang=en, type a role and a place (for example "backend jobs in Cairo"), and open the ready searches. Free, no sign-in.

**Connect your AI:**

The server address is **`https://api.loqta.workers.dev/mcp`**.

1. **Connect your AI app.** In most apps you paste the address, sign in with GitHub and press Allow. There's no key to copy.

   | App | Where |
   |---|---|
   | Claude (web, desktop, mobile) | Settings → Connectors → Add custom connector → paste the address |
   | ChatGPT (Plus, Pro, Business, Enterprise, Edu) | Turn on developer mode, then add a connector with the address and OAuth |
   | Claude Code | `claude mcp add --transport http loqta https://api.loqta.workers.dev/mcp`, then `/mcp` to sign in |
   | Cursor, VS Code (Copilot), Windsurf, Zed, Cline, Gemini CLI, Codex, LM Studio, Goose | Add a remote (HTTP) MCP server with the address; the app opens the sign-in |
   | Gemini app, Le Chat, Perplexity, Grok | Add a custom connector or app by URL, where your plan allows it |
   | Apps without sign-in (JetBrains, Continue, scripts) | Get a key at https://daleel.loqta.workers.dev/keys and send it as `Authorization: Bearer <key>` |
   | Apps that only run local servers | `npx mcp-remote https://api.loqta.workers.dev/mcp` |

   Each GitHub account gets one budget of requests a day, shared by its key and its connected apps. Lost a key? Sign in again at the keys page to replace it.
2. **Add the skill:**
   - **Claude:** upload the `skills/loqta` folder as a skill.
   - **Other assistants:** paste the text of `skills/loqta/SKILL.md` into the assistant's instructions.
3. **Ask your AI to set up your job search.** It will ask you what it needs.

## Contact

- Questions and general contact: [Assem Badr on LinkedIn](https://www.linkedin.com/in/assem-badr/)
- Bugs, wrong results and ideas: [open an issue](https://github.com/AsemBadr01/loqta/issues/new/choose) and pick a form. Your AI can prepare the report: ask it to "prepare a Loqta problem report". It leaves out your personal details and the API key, and you check it before posting, because issues are public. Include the Loqta server version shown in your run report.

## Licence

The skill and this README are licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) (see `LICENSE`). You may share them unchanged, with credit, for non-commercial use. The Loqta server is not open source: all rights reserved.
