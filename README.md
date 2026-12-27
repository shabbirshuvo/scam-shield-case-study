# Scam Shield: is this message a scam?

**Paste a message, see every reason.** Scam Shield checks a message, shop, flat or job offer for signs of a scam. It shows the result, every reason, with a quote or source where there is one, and what to do next. The app is in English and German.

[▶ See a finished example](https://scamshield.shabbir.pro/example) (no account needed) · [Try it with a free account](https://scamshield.shabbir.pro) · [Deutsche Fassung](README.de.md)

[![Scam Shield start page: a parcel text with its suspicious parts marked, rated very likely a scam](screenshots/01-start-en.png)](https://scamshield.shabbir.pro/example)

> This repository is the case study: what the product does and how well it works. The source code is not public; **a code walkthrough is available in interviews.** The parcel message in the pictures is a made-up example.

---

## The problem

Fake parcel fees, bank warnings, flats and job offers look real, and people have to decide under time pressure. A plain "scam" or "not a scam" doesn't help much if nobody says why. And a tool that sounds sure when it isn't can do harm.

Scam Shield shows its reasons, and it says "not sure" when the evidence isn't enough.

## What you can do

1. **Paste a message, shop, flat or job offer** and get a result with every reason, with a quote or source where there is one.
2. **See what to do next,** also if you have already clicked or paid.
3. **Answer a question** if something is unclear, and the check continues.
4. **Look at earlier checks** and share a result by link. You can withdraw the link.
5. **Use it your way:** English or German, light or dark, on a phone or a computer.

You can open the finished example without an account. Checking your own messages needs a free account.

| | |
|---|---|
| ![The result with the next steps](screenshots/02-result-en.png) | ![The reasons: what points to a scam and what points against it](screenshots/03-reasons-en.png) |
| ![The same result in dark mode](screenshots/04-result-dark-en.png) | <img src="screenshots/05-phone-en.png" alt="The result on a phone" width="260"> |

## Results

Tested on 26 December 2026 with 181 real messages from public collections that were new to the app: 86 scams and 95 genuine messages.

| | Result |
|---|---|
| Scams caught | **76 of 86** (88 %) |
| Scams it missed | 10 of 86, all marked "not sure"; none was marked "no warning signs" |
| Genuine messages flagged by mistake | **7 of 95** (7 %), all of them account or order mails |
| Genuine messages marked "not sure" | 50 of 95 |
| Time per message | about 2 seconds (median), without live website checks |

**How to read these numbers**

- With a test of this size, the true rates can be about 80 to 94 % for scams caught and 4 to 14 % for false alarms.
- A second run with the same messages a day later, after small changes to the app, caught 77 of 86 scams and flagged 11 of 95 genuine messages. AI answers also vary a little from run to run.
- Live website checks were switched off in both runs. In the app they are on, so a check of a message with a link can take longer.

**Weak spots**

- About half of the genuine messages got "not sure" instead of a clear answer.
- English text messages were harder (23 of 30 caught) than German phishing mails (37 of 37).
- No checker finds every scam. An unusual one without any known sign can slip through.

## Safety and privacy

- **Fixed rules decide the result, not the AI.** The app never promises that a message is harmless.
- **Personal details are removed before saving:** phone numbers, account numbers and e-mail names.
- **Your checks are yours.** Other users see one only if you share a link, and you can delete your account.

## Tech (high level)

A web app with Next.js, TypeScript, Python, FastAPI and PostgreSQL. It runs in Docker containers and is tested automatically before a release.

## What we learned

- **More AI is not automatically better.** We measured simpler versions too. The extra AI steps mainly improved the explanations, not the detection.
- **"Not sure" is an honest answer, but too many of them make a tool less useful.** That is the next thing to improve.

---

Built by [Shabbir](https://shabbir.pro). Code walkthrough available in interviews.
