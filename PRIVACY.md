# Loqta privacy note

Short version: the Loqta server keeps nothing about your job search, with one exception you choose yourself: a CV behind a chat code is deleted within 15 minutes. Your profile stays with your own AI. If you get your key by signing in with GitHub, the server keeps your numeric GitHub account id next to a one-way hash of your key, and nothing else about you.

## What passes through the server

- **Your job search profile**, sent by your AI with each call that needs it: target roles, skills, years of experience, countries, education, languages and similar settings. It is used to answer that one call and is not saved.
- **Job text your AI read**, such as a job page or a post, sent to be turned into job records. It is not saved.
- **Your CV, only when you ask your AI to check one job for you** (`check_one_job`): the CV and the text of the job post, with what your AI read in them. The CV comes as text or, in apps that hand over files such as ChatGPT, as the file you attached, which the server downloads from that app's storage and reads in memory. The server takes out email addresses, phone numbers and links first, compares the two for that one call, and saves nothing. No AI model of Loqta's reads your CV.
- **What you confirmed about yourself**, if you ask for that check without a CV: a short list your AI shows you first. It is used for that one call and is not saved.
- **Your job history and follow-up list**, if your AI keeps them for you: codes for the jobs you saw, applied to or hid, and what you are waiting for. They are sent with the calls that need them, used to answer that one call, and are not saved.
- **Your API key**, in the request header, to check you have access.

## A code for your CV (only if you ask for one)

- On Daleel's website you can get a code to use in any chat, so the check uses the CV you gave and not a copy from the chat.
- **What is kept**: the text of your CV without email addresses, phone numbers and links, encrypted with a key made from your code. The code itself is not kept.
- **For how long**: it is deleted automatically within 15 minutes. "Delete now" removes it earlier; the code may still work for about a minute after that.
- Anyone who has the code can read that text until then, so keep the code to yourself.

## Finding jobs for you

- When your AI calls `find_jobs`, your profile is used to pick and score jobs for that one call, and is not saved.
- Jooble and Adzuna (job search services) are sent only a job title you are looking for and a country. Nothing about you is sent.
- **What is kept**: public job postings from company career pages (title, company, place, link, date, skills and similar, without contact details), replaced at each refresh. Answers from Jooble and Adzuna are kept for three hours under a one-way code made from the job title, the place and filters such as remote or how recent the posts are. Searches on the home page share these saved answers. None of it says who searched.

## Getting a key with GitHub

- At `https://daleel.loqta.workers.dev/keys` you can sign in with GitHub to get your own key.
- Loqta asks GitHub for **no permissions**. GitHub gives it your public account id and the date your account was made. Loqta uses the date only to turn away accounts younger than 30 days, then throws it away, and it revokes GitHub's access token straight away.
- Loqta never reads or keeps your email address, name or GitHub username.
- **What is kept**, in one row per GitHub account: your numeric GitHub account id, a one-way hash of your key, whether the key is active, and the date it was issued. The id can be matched to your public GitHub profile, so it counts as personal data.
- **Why**: so each GitHub account has one key, signing in again can replace a lost key, and limits apply per account.
- **Deleting it**: on the same page, choose "Delete my key and my record" and sign in. The row is deleted and the key stops working at once. (If an account was banned for abuse, its row is kept so the ban stays.)
- Keys given out by hand are not tied to any GitHub account.

## Connecting an AI app by signing in

- Apps such as Claude, ChatGPT or Cursor can connect by sending you through the same GitHub sign-in, then a Loqta page that names the app and asks you to allow it.
- **What is kept**, per app you connect: one-way hashes of the app's access and refresh tokens and when they expire, under your numeric GitHub account id. A one-time code is kept for five minutes while the app collects its tokens. The app's name, its web address and the day it last signed in are kept too, so you can tell your apps apart.
- On the keys page you can see your connected apps and disconnect any of them. "Delete my key and my record" disconnects them all.

## Searching on the home page

- **What you type** in the search box at https://daleel.loqta.workers.dev/?lang=en is sent to one AI model to be read (Cloudflare Workers AI, or Groq or OpenRouter as backups) and is not saved. What the model makes of it (job titles and a place, nothing about you) is cached for a week under a one-way code made from the words, so the same search is quick next time.
- **Your country**, as Cloudflare sees it from your connection, is used only when your search names no place, and is not saved.
- **Your own AI key**, if you choose to add one: it stays in your browser. With each search it passes through the server to the provider you picked and is never saved or logged. "Forget it" removes it from your browser.
- **Searches per minute** are counted per IP address for a minute to slow down abuse; the address is never stored. Loqta never passes it on. Your browser shows it to Careerjet only if you press the button described below.
- The results are links to the job sites themselves.

## Checking a job on Daleel's page

- **What you send**: your CV and the job post, when you press "Check this job". Email addresses, phone numbers, links and labelled address lines are taken out first. The texts are then read by an AI model at Groq, and the post, your skills, years of experience, career stage, country and city are sent to Loqta for its score.
- **Where it stays**: your CV, without those contact details, and your last results stay in your browser tab until you close it. This way a refresh or a second job doesn't need your CV to be read again. They are not saved on our server. "Check another CV" clears them right away, which is a good idea on a shared computer, because some browsers can reopen a closed tab.
- **One exception, only if you ask for it**: "Get my CV code" keeps the CV text on Loqta's server, encrypted and without those contact details, so you can check it inside your AI assistant. It is deleted within 15 minutes, or earlier with "Delete my CV now".

- **A limit for each visitor**: checks use a small free AI limit that everyone shares, so each visitor gets a number of them a day. To count them, your IP address is turned into a code with a random text. The code, the count and the random text are deleted every day at midnight UTC, and the code can't be turned back into your address. The address itself is never stored, and is not passed on to Daleel.
- **A check that you're a person**: the page may use Cloudflare Turnstile to keep bots out. Cloudflare then looks at your browser, under [its own privacy policy](https://www.cloudflare.com/privacypolicy/). One cookie remembers for 12 hours that you passed. It says nothing about you.

## Searching Careerjet too (only if you press the button)

- For searches in Egypt and the Gulf, the results page has a "Search Careerjet too" button. Pressing it opens Careerjet's own jobs box on the page. Your browser loads the box straight from Careerjet, not through Loqta.
- **What Careerjet gets**: your **IP address**, your **browser details** (what your browser tells every site it opens), Loqta's address, and the job title and place you searched for.
- **Cookies**: Careerjet may use cookies, and its policy also allows cookies from analytics and advertising companies. Careerjet handles all this under [its own privacy policy](https://www.careerjet.com.eg/privacy-policy).
- Nothing is sent to Careerjet unless you press the button. Each press covers one search, and Loqta does not record it.
- Your AI app's calls to Loqta never go to Careerjet. Your AI may give you a link to Loqta's search page, where the same button applies.

## Page analytics

The home page and the key pages may use Cloudflare Web Analytics to count visits and page load times. It sets no cookies and does not follow you across sites. Only the project owner sees the totals, in Cloudflare's dashboard. Calls from your AI app to the server are not part of it.

## What the server never asks for

- Your email address or phone number in your profile: it has no field for them. A CV you ask to have checked may hold them; the server removes them before the check and never sends them back. Drafts come back with placeholders such as `{{email}}`, and your AI fills them in on your side.
- Your passwords or logins to any site. The server never logs in anywhere.

## What the server keeps

- **No profiles, drafts or answers, and none of the job text your AI sends.** The only job postings kept are the public ones described above.
- **No CVs**, except the encrypted copy behind a code you asked for, for up to 15 minutes.
- **No request logs.** Logging is off; if it is ever turned on to follow errors, only the type of error is recorded, never what you sent.
- **A daily request count per key**: today's date and a number, stored under a short code made from your key's hash. It enforces the daily limit, and it cannot be turned back into your key.
- Only hashes of API keys, never the keys themselves.
- **For keys from GitHub sign-in**: the row described above (GitHub account id, key hash, status, issue date). Daily counts for these keys, and for connected apps, are kept under a short code made from the account id.
- **For connected apps**: token hashes, expiry dates and the app's name and address, as described above.
- **For visitors of Daleel's page**: a count under a code that changes every day, as described above.

## Others involved

- **Cloudflare** runs the server and sees visitors' IP addresses as part of running it, under its own privacy policy. To slow down abuse, the sign-in pages count attempts per IP address for a minute; Loqta never stores the address.
- **Careerjet** shows its jobs box, only if you press "Search Careerjet too", as described above.
- **GitHub** handles the sign-in under its own privacy policy. You can remove Loqta from your authorized apps in GitHub's settings at any time.
- **Your AI assistant** (for example Claude) keeps your profile and history, under that assistant's own privacy terms.
- **GitHub issues are public.** If you report a problem, leave out personal details; the skill tells your AI to remove them before you post.

## Questions

Ask on [LinkedIn](https://www.linkedin.com/in/assem-badr/) or open an issue on this repository.

This note describes how Loqta is built. It is not legal advice.
