# Letterwise *(working title)*

**Take a photo of an official letter and get, in plain words, what it is, whether you need to act, and by when.**

> **Source code is private.** This repo shows the product: the problem, the decisions behind it and the full [product spec](docs/product-spec.md) I work from. If you're hiring and want to see the code too, [get in touch](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-my-letters.png" width="260" alt="My letters: six tiles for overdue, due today, due in 7 days, due in 30 days, no date and no action needed">
  <img src="screenshots/03-answer-amber.png" width="260" alt="Answer screen: amber band, Pay £148.00 by Sat 2 January">
  <img src="screenshots/09-add-the-date.png" width="260" alt="When is it due? calendar">
</p>

## The problem

Bills, council tax, parking tickets and tax letters are long, formal and full of jargon. People who struggle with them put them in a drawer or wait for a relative to read them, and a missed one can mean a fine, a lost benefit or debt.

**Who it's for:** older people, people reading English as a second language, and people with dyslexia or anxiety about post. Existing letter tools are mostly built for businesses and accountants.

**Why now:** AI that reads photos has only recently become good enough to read an angled letter and pull out the sender, amounts and dates.

**What it is not:** it explains letters and drafts replies. It doesn't give legal or financial advice, and it never sends anything on your behalf.

## What success looks like

| Moment | Target |
| --- | --- |
| Reading a letter | From photo to plain answer in under 15 seconds |
| Understanding it | Readable by someone with a reading age of about 9 |
| Acting on it | Every letter that needs action ends with a real date and numbered steps |
| Not forgetting | No letter that needs action passes its deadline without at least two reminders |

**The mistake that matters most is a wrong deadline**, so accuracy on dates is measured before anything else (see Results).

**Not tested with users or real paper letters yet.** Those are the next two steps.

## What I built, and what I left out

**Built:** scanning up to 4 pages; a traffic-light answer; the plain-words version with tickable next steps; My letters grouped by when each is due; adding or correcting a date; reminders; a draft reply with gaps marked in [BRACKETS]; read aloud; and "tell someone I trust".

**Left out of the first version, on purpose:**

- **Accounts and cloud storage.** Letters hold names, account numbers and sometimes health or benefit details, so they stay on the phone. The photo is read, then thrown away.
- **Sending replies.** The app drafts; the person edits and sends it themselves.
- **Countries other than the UK.**

<p>
  <img src="screenshots/04-answer-red.png" width="200" alt="Red: act now, 3 days left">
  <img src="screenshots/05-answer-green.png" width="200" alt="Green: nothing to do">
  <img src="screenshots/06-answer-grey.png" width="200" alt="Grey: couldn't find a deadline">
  <img src="screenshots/07-optional-date.png" width="200" alt="Green with an optional date: Nothing you must do">
</p>

## Key decisions

- **Never show a wrong date.** A deadline that isn't a real date, or has no quote from the letter behind it, is dropped and the letter turns grey ("check the date") rather than guessing. The exact sentence each deadline came from is shown so the person can check it.
- **Colour is never the only signal.** Red, amber, green and grey each have their own words and icon, for people with colour blindness and for screen readers.
- **Only urgent when missing the date costs something.** Testing showed that "contact us before 3 January *if you think this is wrong*" was shown as urgent when most people need to do nothing. Those dates are now marked optional and shown calmly. As a safety rule, a letter that says you *must* act is never shown as optional, whatever the AI says.
- **A calendar, not a typed date.** Tapping a day is easier for people with dyslexia or shaky hands, and it can't produce an invalid date like 31 February.
- **Explain, don't advise.** For court, bailiff and debt letters, the last step points to free advice such as Citizens Advice.
- **Cap the cost before it's needed.** The AI call is made on the server, and daily limits per phone, per connection and in total cap the AI bill at about $12 a day.

## Results so far

I wrote 20 made-up letters (council tax, parking tickets, electricity, broadband and refunds), with an answer key and a script that sends them to the live server the way the phone does.

- **20 of 20** right on whether you need to act, the deadline, the amount to pay and the reference number. That includes "within 7 days of the date of this notice", parking tickets with a cheaper early price, an overdue letter and a letter with no date at all.
- **8.1 seconds** a letter (median), against the 15-second target.
- **The test found two weak spots:** optional dates looked urgent, and refunds had no amount. I added both to the AI's answer and re-tested: **9 of 9** right on the letters re-run so far.
- **About 2 to 4 US cents** of AI cost a letter (estimated), or 20 to 40 cents a month for someone getting 10 letters.
- **27 automated tests** across the app and server.

These were clean computer images, not photos of paper, so real letters will be harder.

<p>
  <img src="screenshots/02-due-this-week.png" width="200" alt="Due in the next 7 days">
  <img src="screenshots/10-no-date.png" width="200" alt="No date found, with Add the date">
  <img src="screenshots/08-no-action.png" width="200" alt="No action needed, with refunds shown as money coming back">
  <img src="screenshots/12-reply.png" width="200" alt="Draft reply">
</p>

## Design

I explored three directions for the whole flow (Clear Paper, Traffic Light and Helper Chat) and built **Traffic Light**. For the home screen I drew three more options (Sections, Tiles and Agenda) and chose Tiles. Once in use, overdue, no-date and no-action letters were easy to miss in it, so I revised it to give each its own tile.

<p>
  <img src="screenshots/11-scan.png" width="200" alt="Scan">
  <img src="screenshots/13-remind.png" width="200" alt="Reminder options">
</p>

## Open questions and what's next

1. **Real letters.** Test 10 to 20 anonymised photos of real paper, with creases, shadows and odd angles.
2. **Re-run the last 11 test letters** after the optional-date change.
3. **Close the fake-install gap** with Apple App Attest and Google Play Integrity before a public launch.

**Decisions still open**

- [ ] Price: free, a free limit then a subscription, or free and funded by charities and councils.
- [ ] Which AI model: the current one, or a model at half the price if it's accurate enough on real letters.
- [ ] UK only at launch, or more countries.
- [ ] Letters on the phone only, or an account with cloud backup.

**Known risks:** a wrong deadline could cost someone money, which the guards above reduce but can't remove. Some of the people this is for may not own a smartphone.

## How it's built

- **Phone app:** React Native with Expo, in TypeScript, for iPhone and Android.
- **AI:** Claude reads 1 to 4 page photos and returns a fixed set of fields, checked on the server and again on the phone.
- **Server:** a Cloudflare Worker with a Durable Object for the daily limits, and signed install tokens instead of accounts.
- **Shared code** for the answer format, the urgency colour rule, deadlines and reminder dates, used by both the app and the server.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
