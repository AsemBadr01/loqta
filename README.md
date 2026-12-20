# Loqta (لُقطة)

In Egypt a *loqta* is a great find you shouldn't miss. Loqta is a job search helper for AI assistants: an MCP server that plans a daily job search, reads postings, decides which jobs to apply to, surface or skip (and says why), and drafts applications. Your own AI does the browsing and talking, and nothing is sent or submitted without you.

This repository holds only the thin client skill that tells your AI how to use the server. The server itself is private.

## How it works

- **Your AI** builds your profile with you, opens job sites, reads postings, and shows you everything before it is sent.
- **The Loqta server** returns the search plan with ready links, structured job records, a decision with a reason for each job, a scam risk check, application drafts and form answers.
- **The server never browses, sends or submits anything**, and never logs in anywhere for you.

Any role works: 24 built-in role families, plus "other" for any field you describe.

## Privacy

- The server stores nothing about your job search. Your profile stays with your AI and is sent with each call.
- If you get a key by signing in with GitHub, the server keeps only your numeric GitHub account id and a hash of your key (never your email, name or username). You can delete both yourself.
- The profile has no email or phone field. Drafts come back with placeholders that your AI fills in on your side.
- Request bodies are never logged.

The full note is in [PRIVACY.md](PRIVACY.md).

## Use it

1. Get an API key: sign in with GitHub at https://api.loqta.workers.dev/keys. The key is shown once; signing in again replaces a lost one. The server address is `https://api.loqta.workers.dev/mcp`.
2. Add the server to your MCP client as a remote (Streamable HTTP) server, with the key in the `Authorization: Bearer <key>` header.
3. Add the skill:
   - **Claude:** upload the `skills/loqta` folder as a skill.
   - **Other assistants:** paste the text of `skills/loqta/SKILL.md` into the assistant's instructions.
4. Ask your AI to set up your job search. It will ask you what it needs.

## Contact

- Questions and general contact: [Assem Badr on LinkedIn](https://www.linkedin.com/in/assem-badr/)
- Bugs, wrong results and ideas: [open an issue](https://github.com/AsemBadr01/loqta/issues/new/choose) and pick a form. Your AI can prepare the report: ask it to "prepare a Loqta problem report". It leaves out your personal details and the API key, and you check it before posting, because issues are public. Include the Loqta server version shown in your run report.

## Licence

The skill and this README are licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) (see `LICENSE`). You may share them unchanged, with credit, for non-commercial use. The Loqta server is not open source: all rights reserved.
