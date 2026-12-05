# Letterwise: product spec

*This is the working spec I keep while building Letterwise. It is shared as written, open decisions and known risks included. Last updated 5 December 2026. Screenshots of the built app are in the [README](../README.md).*

## Overview

Letterwise turns a photo of an official letter into four plain answers: what it is, whether you need to act, by when, and what to do next. "Letterwise" is a working title.

**Who it is for.** Ordinary people who get official post and find it hard to read or act on: older people, people reading in a second language, and people with dyslexia or anxiety about post. It is not a tool for businesses or accountants.

**The letters.** Bills, tax notices, insurance letters, school forms and council letters. The first version assumes UK letters (council, HMRC, DWP, energy and water bills); other countries are an open decision below.

**Why it matters.** A missed letter can mean a fine, lost benefits or debt, and the people above miss them most often. Existing letter tools are mostly built for businesses.

**Why now.** AI that reads photos only recently became good enough to read a crumpled, angled letter and pull out the sender, amounts and dates.

**What it is not.** It explains letters and drafts replies; it does not give legal or financial advice, and it does not send anything on your behalf.

What a person does in the app:

1. Take a photo of the letter (or pick one from the camera roll).
2. Read the plain-words summary: what it is and whether to act.
3. See the deadline and next steps, and copy a draft reply if one is needed.
4. Turn on a reminder before the deadline.

**Status.** All the work so far was merged on 5 Dec 2026: version 1, the server lock-down, adding or correcting a date, the example letters, the new My letters screen, and optional dates with money coming in. The server is live on Cloudflare and has read real letters with Claude Opus 5.5 since 5 December 2026.

## Feasibility

It can be built now, at roughly 2 to 4 US cents of AI cost per letter. The hard parts are getting things right every time and handling private data, not the technology.

**Reading the letter.** One AI call takes the photo and returns a fixed set of fields: sender, letter type, summary, action needed (yes / no / maybe), deadline, amount, reference number and next steps. Fixed fields let the app show the same layout every time and check the answer before showing it.

**Cost per letter (estimate, to be measured).** A phone photo plus instructions is about 5,000 to 7,000 tokens in and about 800 tokens out.

| Model | Price in / out (per million tokens) | Estimated cost per letter |
| --- | --- | --- |
| Claude Opus 5.5 | $4 / $20 | about $0.04 |
| Claude Sonnet 5.5 | $2 / $10 | about $0.02 |

At 10 letters a person a month, that is 20 to 40 cents a person. We start on Opus 5.5 for accuracy and test whether Sonnet 5.5 holds up on real letters.

**Cost limits (built 4 Dec 2026).** Each phone gets a signed token on first use, and the server refuses requests without one. Letters are counted before the AI call, and the counts reset at midnight UTC:

| Limit | Per day |
| --- | --- |
| Letters per phone | 10 |
| Letters per internet connection | 30 |
| Letters in total, across everyone | 300 |
| New phones per internet connection | 5 |

The total caps the worst day's AI bill at about $12. Each number can be changed without changing the app.

- [ ] Are 10 letters a day per phone enough? Most people get a few official letters a week, so it should be.

**Getting it right.** A wrong deadline is the worst mistake the app can make. Three guards:

- The app shows the deadline next to the exact words it came from in the letter, so the person can check it.
- When a date or amount is unclear, the app says "I couldn't read this clearly" instead of guessing.
- Before launch, we test on a set of real (anonymised) letters and count how often the deadline and amount are right.

**First accuracy test (5 Dec 2026).** 20 made-up letters, with invented senders and dates spread from overdue to February, sent to the live server the way the phone sends them:

| Letter type | Letters | Right |
| --- | --- | --- |
| Council tax (bill change, reminder, final notice, discount review, refund) | 5 | 5 |
| Parking (council penalty, notice to owner, charge certificate, private charge, appeal accepted) | 5 | 5 |
| Electricity (bill, statement, arrears, Direct Debit rise, refund) | 5 | 5 |
| Broadband (bill, price rise, arrears, failed payment) | 4 | 4 |
| Insurance refund | 1 | 1 |

All 20 had the right action, deadline, amount to pay and reference. That includes the tricky cases: a deadline given as "within 7 days of the date of this notice", parking tickets with a cheaper early price, an overdue letter, and a letter with no date at all, which correctly came back grey. The first answer key scored 16 of 20, but all four misses were mistakes in the key, not in the app. Each answer took 8.1 seconds (median), ranging from 3.7 to 15.1.

These were clean computer images, not photos of paper, so real letters will be harder.

**Privacy.** Letters hold names, addresses, account numbers and sometimes health or benefit details. The photo is sent to the AI to be read and is not used to train it. We store as little as possible: the first version keeps letters on the phone only.

**Not legal advice.** The app explains and drafts; it says so on every answer, and for court, immigration or debt-collection letters it points to free advice services.

## Feature 1: Explain a letter

**The problem.** Official letters are long, formal and full of jargon. People who struggle with them often put them in a drawer, or rely on a relative to read them, and important ones get missed.

**Goal.** From photo to plain answer in under 15 seconds, readable by someone with a reading age of about 9.

**Solution.**

- One big "Scan a letter" button on the home screen. The camera finds the page edges; multi-page letters are added page by page.
- The answer leads with two lines: **what this is** ("A council tax bill from Leeds City Council") and **do I need to do anything** (Yes / No / Maybe, in colour and words).
- A short summary in plain words under that, with key facts pulled out: amount, reference number, who it is from.
- "Read it to me" plays the answer aloud, for people with dyslexia or low vision.
- "Explain it in…" switches the answer to another language; the letter stays in English.
- "Is this a scam?" check: the app flags signs of fake letters, such as payment to a personal account or urgent threats.

**Design.** Three directions for the answer screen were drawn: A Clear Paper, B Traffic Light, C Helper Chat. B was chosen on 4 Dec 2026. Each had a full clickable flow: Home, Scan, Reading, Answer, Draft reply, Reminder, My letters. Built in version 1 (4 Dec 2026).

## Feature 2: Deadline, next steps and a draft reply

**The problem.** Even when people understand a letter, they often don't know what to do next or how to word a reply. Deadlines are buried in the text ("within 28 days of the date of this notice") and have to be worked out.

**Goal.** Every letter that needs action ends with a real date and a numbered list of steps. Writing a reply takes under a minute.

**Solution.**

- The deadline is shown as a real date and a countdown ("Pay by 2 January · 29 days left"). Relative deadlines are worked out from the letter's date, and the original sentence is shown underneath so the person can check it.
- Next steps as a short numbered list, each one a single action: "Call 0113 …", "Pay online at …", "Fill in page 2 and post it back".
- When a reply is needed (an appeal, a payment plan, a change of details), the app drafts a short, polite letter or email using the reference number from the letter. The person edits it, then copies, shares or prints it. The app never sends it itself.
- When there are free advice services for that kind of letter (for example Citizens Advice for debt), the app links to them.

**Urgency colour.** The top band changes colour with how much time is left. The same colours mark each letter in My letters.

| Colour | When | Label on the band |
| --- | --- | --- |
| Green | No action needed | NO ACTION NEEDED |
| Amber | Action needed, more than 7 days left | ACTION NEEDED |
| Red | 7 days or fewer left, or overdue | ACT NOW · 3 DAYS LEFT, or OVERDUE |
| Grey | Action may be needed, but no deadline could be read | CHECK THE DATE |

Colour is never the only signal: each state has its own words and icon. Red starts 7 days out, the same day as the first reminder. In the grey state the person can type the date in themselves.

**Design.** Built in version 1, including the draft reply (copy, share or print; the app never sends it). The draft is a payment-plan email with [AMOUNT] and [YOUR NAME] gaps to fill in. The bar under the headline fills as the deadline gets close: empty at 30 or more days left, full on the day.

## Feature 3: Reminders and my letters

**The problem.** Knowing the deadline today doesn't help if it's forgotten in three weeks. Letters also pile up, and it's hard to see which ones are still open.

**Goal.** No letter that needs action passes its deadline without at least two reminders.

**Solution.**

- One tap to "Remind me". By default the phone reminds 7 days and 1 day before the deadline; the person can change both.
- A "My letters" list with three groups: **To do** (soonest deadline first), **Waiting** (replied, waiting for an answer) and **Done**.
- Marking a letter done stops its reminders.
- Optional: share a letter's summary with a trusted person (a child, carer or support worker) so someone else knows about the deadline.

**Design.** Built in version 1. Reminders go off at 9am on the chosen days; marking a letter done cancels them. "Tell someone I trust" opens the phone's share sheet with the summary.

## Feature 4: Add or correct the date

**The problem.** When the app can't find a deadline, the letter turns grey ("CHECK THE DATE"). In version 1 that was a dead end: no colour, no countdown, no reminders. The answer screen also tells people to check the date against the letter, but if the date was wrong they couldn't fix it.

**Goal.** Every letter that needs action can get a correct date in two taps, so it gets a colour and reminders like any other.

**Solution.**

- Grey letters show an **Add the date** button. It opens "When is it due?": a big calendar, Monday first as UK calendars are, with today circled.
- Tapping a day shows "Due Friday 18 December · 13 days left" before anything is saved.
- Letters where the AI found a date show **Wrong date? Change it** under the quote from the letter.
- A date the person added is labelled "Date you added", not passed off as read from the letter. They can change it, or remove it to go back to grey.
- Changing a date cancels the old reminders and opens the reminder sheet again, so no reminder fires for the wrong day.
- You can pick dates up to a year back (for overdue letters) and two years ahead.

**Design.** Built 5 Dec 2026. We chose a calendar over typing a date because tapping a day is easier for people with dyslexia or shaky hands, and it can't produce an invalid date like 31 February.

- [ ] Should it ask "Did you mean this date?" when someone picks a day in the past?

## Feature 5: My letters, grouped by when it's due

**The problem.** The home screen has only two lists, To do and Done. With a handful of letters you can't see at a glance what has to happen today, this week or this month. Once the app was in use on a phone, it felt too basic.

**Goal.** Open the app and know within a few seconds what is due today, in the next 7 days and in the next 30 days, and how much money that is.

**Solution.**

- Letters are grouped: **Due today**, **Due in 7 days** and **Due in 30 days**.
- Four more groups make sure no letter disappears: **Overdue** goes first, then **Later** (more than 30 days away), **No date yet** (grey letters) and **Done**.
- Each group shows how many letters it holds, and the total to pay where there are amounts.
- The group colours follow the traffic-light rule: red for overdue and the next 7 days, amber for later, grey for no date, green for done.

**Design.** Three options, drawn 5 Dec 2026:

- **A · Sections:** every group in one scrolling list, with the Scan button at the top. Simple, but it gets long.
- **B · Tiles:** three big counts at the top (Today, 7 days, 30 days). Tap one to see its letters. Overdue shows as a red banner, and Scan sits fixed at the bottom. The shortest screen.
- **C · Agenda:** reads like a diary, with the day of the month beside each letter. The easiest way to see dates, but it gets long too.

**B2 · Tiles, revised (5 Dec 2026).** B was liked, but in it overdue, no date and no action needed were easy to miss. In B2 every state gets its own tile, in two rows of three:

| Row | Tile 1 | Tile 2 | Tile 3 |
| --- | --- | --- | --- |
| Act soon (red) | Overdue | Due today | Due in 7 days |
| Everything else | Due in 30 days (amber) | No date (grey) | No action needed (green) |

Tap a tile to see its letters below. The app opens on the most urgent tile that has letters.

- **Overdue** shows each letter with "15 DAYS OVERDUE" and a line about getting free advice.
- **No date** gives each letter an **Add the date** button right in the list.
- **No action needed** shows refunds as money coming to you, in green (+£142.60), and says why nothing is needed ("Paid by Direct Debit").
- **Later** (more than 30 days away) and **Done** (letters you dealt with) are smaller links under the list.

**Built: B2 (5 Dec 2026).** Chosen over A and C.

- Totals use the first £ amount on each letter. A parking ticket that is £35 early or £70 later counts as £35.
- A refund shows as "+£" in green, using the AI's **money coming to you** field (added 5 Dec 2026, see Feature 6). Letters saved before then fall back to guessing from the letter type.

## Feature 6: Optional dates and money coming to you

**The problem.** The 20-letter test found two weak spots. A letter that says "contact us before 3 January *if you think this is wrong*" turned amber with "Act by Sat 2 January", even though most people need to do nothing. Refunds had no amount at all, because the AI's amount field only covers money you pay, so the app had to guess them.

**Goal.** Only show a letter as urgent when missing the date costs something, and show refunds as money coming to you.

**Solution.**

- The AI now says whether a date is **optional**: true only when you can safely do nothing and the date matters only if you choose to act (to disagree, appeal, switch or leave). If missing it costs anything, such as a fee, a fine, a higher price or a lost discount, it stays required.
- As a safety rule, a letter that says you **must** act is never shown as optional, whatever the AI says.
- Optional-date letters are green, "Nothing you must do", with "Only if you want to act: by Saturday 2 January · 28 days left". Reminders are still offered. They sit under No action needed and don't count towards the totals to pay.
- A new **money coming to you** field holds refunds and credits. It shows as "MONEY TO YOU" on the answer screen and "+£" in green in the list and on the No action needed tile.
- Older saved letters, and answers from an older server, still work.

**Design.** Built 5 Dec 2026 and merged into main.

**Re-test.** 9 of 9 letters were right on every check, including both optional-date letters and all three refunds. The run stopped at the daily limit for one internet connection, so 11 letters still need re-running.

## Open decisions and known risks

**Open decisions**

- [x] Design direction: B, Traffic Light (decided 4 Dec 2026). A and C were not chosen.
- [x] Platform: phone app first, built with Expo for iOS and Android (decided 4 Dec 2026).
- [ ] Name: keep "Letterwise" or choose another.
- [ ] Country: UK only at launch, or more.
- [ ] Where letters are stored: on the phone only, or an account with cloud backup.
- [ ] AI model: Opus 5.5, or Sonnet 5.5 if it is accurate enough on real letters.
- [ ] Price: free, a free limit then a subscription, or free funded by charities and councils.

**Known risks**

- A wrong deadline or amount could cost someone money. The guards in Feasibility reduce this but can't remove it.
- Letters are sensitive. A data leak would be very serious, so the first version keeps them on the phone.
- No real letters to test on yet. Accuracy numbers will be added once we have a test set.
- Some people the app is for may not own a smartphone, or may struggle with any app at all.

**Known issues in version 1**

- Accuracy has only been measured on made-up letters: 20 of 20 right (see Feasibility). Photos of real paper, with creases, shadows and odd angles, haven't been tested yet.
- Each phone's token proves the request came from a Letterwise install, not from a real phone. Someone could still script fake installs, but only within the daily limits. Apple App Attest and Google Play Integrity would close this before a public launch.
- Reminders can't be fully tested in Expo Go; they need a development build.
- Scanning doesn't find the page edges automatically; the corners on screen are only a guide.
