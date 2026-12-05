# Letterwise *(working title)*

**Take a photo of an official letter and get, in plain words, what it is, whether you need to act, and by when.**

Bills, council tax, parking tickets and tax letters are hard to read, and a missed one can mean a fine, a lost benefit or debt. That hurts older people, people reading English as a second language, and people with dyslexia or anxiety about post the most. Letterwise reads the letter with AI, explains it at a reading age of about 9, and reminds you before the deadline.

> **Source code is private.** This is an early-stage product. If you're hiring and want to look at the code, [contact me](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-my-letters.png" width="260" alt="My letters: six tiles for overdue, due today, due in 7 days, due in 30 days, no date and no action needed">
  <img src="screenshots/03-answer-amber.png" width="260" alt="Answer screen: amber band, Pay £148.00 by Sat 2 January">
  <img src="screenshots/09-add-the-date.png" width="260" alt="When is it due? calendar">
</p>

## At a glance

| | |
|---|---|
| **Phone app** | React Native with Expo, in TypeScript, for iPhone and Android |
| **AI** | Claude reads 1 to 4 page photos and returns a structured answer (JSON schema), which is checked on the server and again on the phone |
| **Server** | Cloudflare Worker with a Durable Object for daily limits, and signed install tokens instead of accounts |
| **Shared code** | One package for the answer format and checks, the urgency colour rule, deadlines and reminder dates, used by the app and the server |
| **Tests** | 27 tests, plus a 20-letter accuracy test against the live server |
| **Status** | Working on a phone against the live server. Accuracy is measured on made-up letters; photos of real paper are next. |

## What it does

- **Scan:** photograph a letter (up to 4 pages) or pick a photo. The photo is read, then thrown away: letters stay on the phone.
- **A traffic-light answer:** a coloured band says how urgent it is, always in words as well as colour. **Red** means overdue or 7 days or fewer, **amber** means act soon, **green** means nothing you must do, and **grey** means no date was found.
- **The plain-words version:** what the letter is, who sent it, the amount to pay or money coming to you, the reference number, and tickable next steps. The exact sentence the deadline came from is shown so you can check it.
- **My letters by when it's due:** six tiles (Overdue, Due today, Due in 7 days, Due in 30 days, No date, No action needed), each with a count and the total to pay. Tap one to see its letters.
- **Dates you can trust:** when no date is found you can add it from a big calendar, and any date can be corrected. A date that only matters if you *choose* to act ("contact us before 3 January if you think this is wrong") is shown calmly, not as urgent.
- **Act on it:** reminders at 9am (7 days before, 1 day before, on the day), a draft reply with the gaps marked in [BRACKETS], read aloud, and "tell someone I trust".

<p>
  <img src="screenshots/04-answer-red.png" width="200" alt="Red: act now, 3 days left">
  <img src="screenshots/05-answer-green.png" width="200" alt="Green: nothing to do">
  <img src="screenshots/06-answer-grey.png" width="200" alt="Grey: couldn't find a deadline">
  <img src="screenshots/07-optional-date.png" width="200" alt="Green with an optional date: Nothing you must do">
</p>
<p>
  <img src="screenshots/02-due-this-week.png" width="200" alt="Due in the next 7 days">
  <img src="screenshots/10-no-date.png" width="200" alt="No date found, with Add the date">
  <img src="screenshots/08-no-action.png" width="200" alt="No action needed, with refunds shown as money coming back">
  <img src="screenshots/12-reply.png" width="200" alt="Draft reply">
</p>
<p>
  <img src="screenshots/11-scan.png" width="200" alt="Scan">
  <img src="screenshots/13-remind.png" width="200" alt="Reminder options">
</p>

## How well it reads letters

I wrote 20 made-up letters (council tax, parking tickets, electricity, broadband and refunds), with an answer key and a script that sends them to the server the way the phone does.

- **20 of 20** right on whether you need to act, the deadline, the amount to pay and the reference number. That includes "within 7 days of the date of this notice", parking tickets with a cheaper early price, an overdue letter, and a letter with no date at all.
- About **8 seconds** a letter.
- The test found two weak spots: optional dates looked urgent, and refunds had no amount. I added both to the AI's answer and re-tested: **9 of 9** right on the letters re-run so far.

## Product decisions

- **Never show a wrong date.** A deadline that isn't a real date, or has no quote from the letter behind it, is dropped and the letter turns grey ("check the date") rather than guessing.
- **Colour is never the only signal.** Every state has its own words and icon, for people with colour blindness and for screen readers.
- **Explain, don't advise.** For court, bailiff and debt letters, the last step points to free advice such as Citizens Advice.
- **The AI key never ships in the app.** The server makes the AI call, and daily limits per phone, per connection and in total cap the AI bill at about $12 a day.

## Design

I explored three directions for the whole flow (Clear Paper, Traffic Light and Helper Chat) and built **Traffic Light**. For the home screen I drew three more options (Sections, Tiles and Agenda), chose Tiles, and revised it so overdue, no-date and no-action letters each get their own tile.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
