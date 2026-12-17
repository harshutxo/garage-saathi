# Claims tracker: every claim carried to its money, and new claims that chase themselves

**Stage 1 (UX) of `docs/v2/PIPELINE.md`. Slug: `claims-tracker`.** Written 2026-12-17.
Branch `feature/claims-tracker-plan`, on top of `feature/insurance-tracker` (PR #25, not merged). What PR #25 built is
"today" in this document.

**Input.** The owner's request of 2026-12-17 and the facts gathered from his sorted Drive folder of past claims
(`.superpowers/claims-plan/facts.md`, the only source used here on the claims data). Nobody writing this opened the
folder. No claim, name, phone number or claim number from it appears below; only its counts do.

**Short names used below:**
- **T-UX / T-UI / T-C** = `insurance-tracker-ux.md` / `-ui.md` / `-contract.md`
- **C-UX / C-C** = `insurance-claim-mail-ux.md` / `-contract.md`
- **OA** = `insurance-tracker-owner-answers.md` (wins over T-UX, T-UI, T-C)
- **N-UX** = `insurance-tracker-next-ux.md` (the claim screens as they are in Saathi Next)
- **Facts** = `.superpowers/claims-plan/facts.md`
- **Review** = `docs/v2/reviews/insurance-tracker.md`

---

## 0. Before anything else

### 0.1 What the owner asked for

Two things (Facts, "The request"):
1. **A tracker built on his sorted claims.** 277 past claims, each in a folder, with one index sheet.
2. **A new-claim system "automated end to end"**, from the accident to the money in the bank.

He also asked what is missing from him or the office, and for ETAs. Those are sections 9 and 10.

### 0.2 What the data says (Facts, "Counts")

| Fact | Number |
|---|---|
| Past claims in the index | 277: 153 settled and paid, 60 old with no result, 43 open, 14 closed, 7 rejected |
| Where the 60 "no result" claims stopped | 41 at papers asked, 10 at survey, 9 at accident reported |
| Where the 43 open claims stand | 18 papers asked, 13 survey, 5 reported and waiting for a survey, 3 under investigation, 2 grievance, 2 approved and waiting for payment |
| Paid share of the amount claimed | 38%, over the 40 rows that have both figures |
| Days from accident to payment | median 102, middle half 60 to 199 (103 rows) |
| Age of open claims | median 237 days; 26 over 180 days; 12 over a year |
| Open claims with a claimed amount | 11, about Rs 1.15 crore together |
| Missing values | 51 with no claim number, 23 with no bus, 77 with no accident date |
| Insurers | National Insurance 204, Oriental 40, New India 15, United India 14, three others 4 |
| Buses | 110 distinct; the most on one bus is 12; 39 buses have 3 or more |
| Papers per claim | median 8; 49 claims hold only the insurer's mail |

**The reading.** Money is lost while a claim waits for papers. 59 claims (18 open, 41 old) stopped at "papers asked".
Nothing reminds anyone. The papers asked for are the same few kinds each time, and most of them already exist
somewhere: the bus's papers, the policy, the driver's licence, the repair bills. "Next step" is the most useful
column in the sheet, and one person writes it by hand.

**What the reading does not prove.** The 38% is from 40 claims only. Some of the gap is depreciation and the excess,
which no tracker can move. `UNKNOWN: of the gap between claimed and paid, how much was cut for depreciation and excess,
and how much for papers that never reached the insurer? The surveyor's assessment letters would say.`

### 0.3 What PR #25 already built, and what this feature does to it

There is one claims system. This feature grows it. It does not build a second one beside it.

| Built in PR #25 | Where it is written down | What this feature does |
|---|---|---|
| Log an accident with bus and photos, then "Prepare the insurance claim" | C-UX §3A; N-UX §3.5 | **Kept.** Preparing a claim now also starts its paper list and its first next step (§3 C) |
| The claim mail: one mail per accident, sent by the server, or "Told the insurer another way" | C-UX §3B, §3D; C-C §2.2 | **Kept** for the first notice. **Changed:** a claim may now send further mails, for papers and for chasing (§3 E). That reverses C-UX §5 "A re-send / follow-up mail" |
| The insurer's claim number, typed in | C-UX §3D1; C-C §4.1 `claimNo` | **Kept.** It can also be offered from a matched insurer mail (§3 G) |
| The steps: survey, estimate, approved, paid, closed (settled / rejected / withdrawn / not claimed) | T-UX §3E; T-C §4.3 | **Kept.** **New steps:** papers asked, investigation, dispute. **New close reason:** "no result" (for old claims) |
| Follow-up notes with "look again on" | T-UX §3E3; T-C §4.2 `claimnotes` | **Kept.** The "look again" date becomes part of the next step |
| Claims list: totals, open claims quietest first, closed below | T-UX §3F; N-UX §3.6 | **Changed:** open claims in the order they need us, each showing its next step (§3 A) |
| Attention / Inbox: claim not sent in the window; claim quiet for 14 days; supervisor suggests not claiming | T-UX §3G; N-UX §3.7 | **Changed:** "quiet 14 days" becomes "next step due" (§3 B). Quiet stays only for a claim with no next step |
| Insurers list: name, claim email, CC, window | C-C §4.3 | **Changed:** each insurer also gets its standard paper list and the addresses its mail comes from (§3 H) |
| Policies, one record per term | T-C §4.1; OA §3 | **Used as it is.** The policy is one of the papers |
| "Not claiming": the owner marks, a supervisor suggests | OA §6 | **Kept** as it is |
| One claim per logged accident, keyed by the accident | C-C §4.1 `id = cl-<incidentId>` | **Changed:** a past claim can exist with no accident logged on a person (§0.5) |
| WhatsApp reminders for insurance renewals | OA §5 | **Reused** for a daily claims message (§3 F) |

### 0.4 Where it is built

**Saathi Next only.** The live root serves Saathi Next, and nobody reaches `/v2` (N-UX "Why"). The rules stay in the
shared data module (`v2/claimrules.js`, the integrator's ruling in N-UX "For the integrator"), so v2's existing claim
screens keep working. They do not grow new screens.

### 0.5 Past claims are claims without a logged accident

Today a claim exists only because an accident was logged on a person (C-C §4.1: one claim per incident). T-UX §3F4
says an old claim goes in by logging the accident on the driver, dated when it happened. That does not work for 277
claims. Most have no driver named, 23 have no bus, and 77 have no date (Facts).

So **a claim may now stand on its own**, as a "past claim". It keeps what the index row says: bus (or "bus not
stated"), accident date (or "not known"), insurer, claim number (or none), status, amounts, and the link to its Drive
folder. It has no driver and no accident record. Every screen treats it like any other claim. It has no draft and no
Send of a first notice, because the insurer was told long ago. How the record is keyed is stage 3's question. The
behaviour asked for: importing the same row twice writes one claim, not two.

### 0.6 Constraints this design works within

- **Privacy is binding.** Aadhaar, PAN and cancelled-cheque copies do not go into the app until `/uploads` requires
  a login. Today any file there opens for anyone who has its link (inventory `02 §4.5`, route `GET /uploads/...`:
  "anyone with the URL"; Review finding 4 checked it on a local server). The paper list tracks these papers (we have
  it, handed over, asked for) **without holding them**. Changing this is "Owner must decide" 2.
- **No ID numbers anywhere.** No field for an Aadhaar, PAN, bank account or IFSC number, in any record or document.
  The paper list records a paper's state, never its contents.
- **Who sees claim money and history is the owner's call** ("Owner must decide" 3). The safe default is the people
  who see claims today: owner and supervisor (T-UX §4, `logIncident`; N-UX §3.0: the office "never").
- **Importing claims is the owner's call** ("Owner must decide" 1). It is a production write. The owner or the office
  runs it. We hand over the tool. Nothing in this branch writes a claim to the live database.
- **The office runs Windows 7 / Chrome 109** on slow PCs, at 1024 to 1279 px wide (inventory `05 §1`). Next's desk
  layout starts at 1280 px; below that the office gets the phone layout (`saathi-next-ux.md` "Office: the desk").
  Every office job here works in the phone layout, at that width, by keyboard. Drivers and supervisors are on phones.
- **What exists for messages.** The server sends claim mail over SMTP (C-C §7). It sends WhatsApp templates (OA §5).
  **It reads no incoming mail.** Anything that reads insurer mail is new and depends on the owner giving access
  (§3 G, "What is missing" 3).

---

## 1. The job

**The person.** Whoever follows up claims. `UNKNOWN: who follows up claims today: a supervisor, an office clerk, the
owner, or an agent? (also asked in T-UX §2, still unanswered)`. The index sheet's "Next step" column was written by
one person (Facts), so it is probably one person. He sits at the office desk PC with the insurer's mails open in the
company mailbox, or he is out with a phone when a surveyor rings.

**The moment.** Morning, at the desk. He wants one answer: **which claims need me today, and what exactly do I do on
each?** For each one he wants the papers ready, so the job is "send these three papers to this surveyor", not
"find out what the surveyor wanted". Then he wants to forget every claim that is waiting on someone else, until it has
waited too long.

**The owner** asks three other questions, less often. How much money is still with the insurers? How does each insurer
treat us (how much it pays, how fast)? Which buses keep having accidents?

**After an accident**, the supervisor wants the insurer told inside its window. That is built (C-UX §1). This feature
takes over from there and carries the claim to the bank.

## 2. What they do today

**Outside the app (Facts, "The sorted folder"):**
- An index sheet, one row per claim, 14 columns. "Next step" is one sentence typed by hand.
- One Drive folder per claim. It holds a merged print file and the original papers, mostly WhatsApp photos and mail
  attachments. The Aadhaar, PAN and cheque copies are in there.
- The insurer's and the surveyor's mails sit in someone's mailbox. Matching a mail to a claim is done by eye. 51
  claims never got a claim number written down.
- Nothing reminds anyone. The open claims are 237 days old at the median.

**In the app, after PR #25 (Saathi Next):**

| Job | Today | Cost (N-UX §3.9, counted by design, not measured) |
|---|---|---|
| See which claims need me today | No such answer. Claims lists open claims quietest first (N-UX §3.6). Inbox raises a claim untouched for 14 days (T-UX §3G) | Not possible |
| Write a step when the surveyor rings | Money, Insurance claims, the claim, the step, Save | 5 taps; 6 for the supervisor |
| Write a step from a quiet Inbox row | Row, step, Save | 3 taps |
| Record "the surveyor asked for these papers" | Only as a follow-up note, in free text | 4 taps plus typing; nothing tracks each paper |
| Put the papers together | Outside the app: Drive, WhatsApp, the bus papers, job cards | Several places, none linked |
| Send papers to the insurer | Outside the app, from someone's mailbox. The app allows one mail per claim (C-UX §5) | Not possible |
| Enter a past claim | Log an accident on a driver, dated back, then "Told another way", then the steps (T-UX §3F4) | About 12 taps per claim, and impossible where there is no driver or bus |
| One bus's claim history | Dropped on purpose (N-UX §5: "This bus's claims" on the bus sheet) | Not possible |
| How each insurer treats us | Nothing | Not possible |
| Who sees claims | Owner and supervisor (`logIncident`). The office never (N-UX §3.0) | |

Live data: 0 claims, no insurers set up (OA §7; N-UX §2).

## 3. The flow

Each part says what the person sees, what he does, and what the system writes. The four kinds of step, used all
through:

- **The system does it by itself.** No person presses anything.
- **The system prepares it; a person presses once.** Anything that reaches an outside party.
- **The system prompts; a person does it in the world.** It reminds and records. It cannot do the act.
- **Stays human.** The app only records that it happened.

### A. Claims: "which claims need someone today?"

The existing Claims list (N-UX §3.6) changes its order and what each row says.

1. **He opens Claims.** Desk: a sidebar item "Claims" (new; N-UX §5 said "revisit at ten open", and there will be 43).
   Phone: Money, then Insurance claims, as today.
2. **He sees the totals**, as today: claimed, approved, received across open claims, if he may see money (§0.6).
3. **Then one list of open claims, in the order they need us:**
   1. **Next step on us, due today or late**, the most late first.
   2. **Waiting on them, and the chase date has come** (insurer, surveyor, investigator, lawyer), the longest wait first.
   3. **No next step set.** A claim with no next step is a claim nobody owns. These rank above the waiting ones.
   4. **Waiting on them, not yet due**, the soonest due first.
4. **Each row says:** the bus (or "bus not stated"), the insurer, the claim number (or "no claim number"), the age, and
   **the next step in words**, with who it waits on and when: "Hand over 3 papers to the surveyor, due today" or
   "Surveyor to send his report, chase on 22 Dec". If money is allowed: claimed and paid.
5. **Search** by registration or claim number. No tabs and no filters (the order is the filter, T-UX §3A3).
6. **Closed claims** sit below under their own heading, newest first, as today. Past claims closed with no result sit
   with them.
7. **Pressing a row opens the claim** (D). Nothing is written by looking.

### B. Inbox: the claims that need someone today

The Inbox already raises claims (N-UX §3.7). The "quiet 14 days" kind changes.

| Row | When | Who sees it | Pressing it opens |
|---|---|---|---|
| "{bus}: {next step}, due today" or "{n} days late" | A next step on us reaches its date | Holders of the claim work (§0.6) | The claim, on that step |
| "{bus}: {who} has not answered for {n} days" | A step waiting on them reaches its chase date | Same | The claim, with the chase ready (E2) |
| "{bus}: no next step" | An open claim with no next step | Same | The next-step sheet |
| "{n} past claims have no next step" | After an import, while any open past claim has none | Same | Bring in the open claims (I2) |
| Untold accident; supervisor suggests not claiming | As built | As built | As built |

- **The 14-day quiet rule stays only for a claim with no next step date.** A next step's own date replaces it.
- **Ranking:** a step on us that is due ranks with today's work. A chase ranks with waiting. This follows the bands
  the Inbox already uses (T-UX §3G puts quiet claims in band 3, Waiting).
- **One row per claim**, never one per paper. 18 claims at "papers asked" with 8 papers each would be 144 rows.
- Writing the step, or moving its date, takes the row away until the next date.

### C. A new claim: from the accident to the insurer told

This is built (C-UX §3; N-UX §3.5). Three things are added. Each is done by the system by itself.

1. **When the claim is prepared, its paper list is started** from the insurer's standard list (H) and what the app
   holds. Each paper is marked where the app knows it (see D3).
2. **The first next step is set:** "Tell the insurer", due at the end of the insurer's window. It is on us.
3. **When the notice is sent or told another way, the next step moves on by itself:** "Insurer to give the claim
   number", on the insurer, chase in 2 working days (default; "Owner must decide" 6 covers the chase gaps).
4. **Hold the bus for the survey (system prompts, person acts).** When a job card is opened on a bus that has an open
   claim with no survey written, the person opening the card (owner or supervisor, `addJob`) sees: "Claim open, survey
   not done. Photograph the damage before repair, or wait for the surveyor." It does not stop the job card. A
   mechanic sees nothing about the claim (deny by default).

   `UNKNOWN: does the insurer allow repair to start before the survey, and does starting early cut the payment? This
   decides whether the prompt is a warning or only a note.`

### D. One claim: where it stands, what is next, and its papers

The existing claim sheet (N-UX §3.6; T-UI §6). It keeps its steps, follow-ups and close. Three parts are added at the
top. In this order, because this is the order he works in.

**D1. The next step.**
- One line: what, on whom, by when. For example "Hand over the papers to the surveyor. On us. Due 20 Dec."
- **"Done"** writes that the step happened, with who and when. Then the system **proposes the next one** from the chain
  in D4. He can take it with one press or change it.
- **"Change"** opens the next-step sheet: pick a step from a short list, or type one; pick who it waits on (us,
  insurer, surveyor, investigator, lawyer, garage); pick the date. Every change is kept as history.
- The step list is the themes of the index sheet's "Next step" column (Facts): get the claim number; get a survey done
  or find the final surveyor; hand over the papers asked for; send the repair bills, invoice and payment receipt; fix a
  reinspection date; courier the originals; ask for the status; check the bank for the payment; dispute (lawyer,
  grievance, Ombudsman); investigator. Plus "Other", typed.

**D2. The steps so far.** As built (survey, estimate, approved, paid, close), with three new ones:
- **Papers asked:** who asked (insurer or surveyor), the date of their letter, and which papers. Picking papers adds
  them to the paper list as "asked for". The papers asked are the main new thing, because 59 claims stopped here.
- **Investigation:** an investigator is on the claim. Date and a note. (3 open claims.)
- **Dispute:** grievance, Ombudsman or lawyer. Date, which, a note. (2 open claims.) The app records it. It does not
  run the case.
- The stage still comes from what is written, never from a dropdown (T-UX §3E2).

**D3. The papers.** One list per claim. Each paper has one state and says where it comes from.

| State | Meaning |
|---|---|
| **In the app** | The app holds it and can attach it |
| **In the office** | We hold it on paper or outside the app. Always the state for Aadhaar, PAN and cheque copies (§0.6) |
| **Asked for** | The insurer or surveyor asked for it, letter dated |
| **Handed over** | Given, with the date and how: by mail from the app, by hand, by courier |
| **Not needed** | Struck off, with a reason |

Where each paper comes from. The system fills in what the app knows by itself:

| Paper | Source in the app | Can the app attach it? |
|---|---|---|
| Policy copy | The policy in force on the accident date (T-C §4.1; OA §3) | Yes |
| Fitness, permit, road tax, PUC | The bus papers (inventory `03 §3.2` `docs[]`) | Yes, if a picture is held |
| RC | **Not held.** There is no RC paper type (C-UX §0(b)) | No: "In the office" |
| Driving licence | The crew record (C-UX §0(b)) | Yes, if held. Off by default, as for the claim mail (C-UX owner answer 7) |
| Damage photos | The accident and the claim (C-C §4.1, §4.2) | Yes |
| Repair invoice and bills | Job cards on this bus since the accident date, and their outside-repair bills (T-UX §3E1 "Our repair cost so far") | Bill pictures: yes. A cost statement from job cards: see "What is missing" 6 |
| Payment receipt | Not held | No |
| Spot survey report, assessment | The surveyor's, not ours | No: "Asked for" or received by mail (G) |
| FIR | Not held (C-UX owner answer 4) | No |
| Claim form, discharge voucher | The insurer's forms, signed by hand | No |
| KYC: Aadhaar, PAN, cancelled cheque | **Never held** until "Owner must decide" 2 | No: "In the office", then "Handed over" |
| Originals | Paper | No: "Handed over", by courier, with the date |

- **"Missing for this claim: 3"** sits at the top, counting papers asked for and not handed over.
- **A past claim** shows its Drive folder link (from the index row). Google decides who can open it, not our link, so
  the papers stay in Drive and the app points at them ("Owner must decide" 7).

**D4. The chain of next steps** (what the system proposes after each step is done). It is a proposal, never forced.

| After | The system proposes | On | Chase after (default) |
|---|---|---|---|
| Notice sent or told | Get the claim number | Insurer | 2 working days |
| Claim number written | Survey | Surveyor | 3 working days |
| Survey done | Send the estimate and repair bills | Us | 7 days |
| Papers asked | Hand over the papers asked for | Us | 7 days from the letter date |
| All asked papers handed over | Surveyor's report / insurer's decision | Insurer | 14 days |
| Approved | Sign the discharge voucher, then check the bank | Us, then the bank | 7 days, then 14 |
| Paid written | Close as settled | Us | Same day |

`UNKNOWN: are these the steps and gaps this office sees? They are read from the index sheet's themes and the usual
order of an Indian motor claim, not told to us. The owner or whoever follows up claims should correct them once.`

### E. Mails that go out: papers and chasing

C-UX §5 dropped every mail after the first notice. That rule is reversed here, because the papers are where the money
is lost. The first notice still goes once, as built.

**E1. The papers mail (system prepares, person presses once).**
1. From the paper list, **"Send papers"** opens a mail to the insurer or to the surveyor. It is filled in: our claim
   reference, the claim number, the bus, the letter it answers, and the papers attached. Each attached paper is
   ticked, and can be unticked.
2. **What is not attached is listed in the mail** as "following by hand or courier". This is where the KYC papers go:
   the mail names them; it never carries them.
3. **One button, naming where it goes**, as the first notice (C-UX §3B4). It needs a connection and is never queued.
4. **The server sends it** and writes who sent what, to whom and when, as for the first notice (C-C §4.1 `sent*`). The
   papers sent are marked "Handed over, by mail, {date}" by the system.
5. **A surveyor's address** is typed on the claim the first time (the survey step already holds the surveyor's name
   and phone, T-C §4.3 `survey`). It is offered again for that surveyor's next claim.

**E2. The chase (system prepares, person presses once).**
- When a step waiting on them reaches its chase date, the Inbox row opens a short status-request mail. It is filled
  in: the claim number, our reference, what we are waiting for, since when. One press sends it.
- The chase is written on the claim, and the chase date moves on by the same gap.
- **Auto-sending the chase without a press** is "Owner must decide" 5. Default: a person presses.

**E3. The print checklist (system does it).** For the courier and for a hand delivery: one page listing the claim,
each paper and whether it is enclosed. It prints from Chrome 109. A merged PDF of every paper is not made (§5).

### F. Reminders (system does it by itself)

- **The Inbox** carries the work (B). That is the first place.
- **A WhatsApp message once a day** to the people the owner names: "Claims needing us today: {n}", then one line per
  claim with the bus and the step. It reuses the server job and template rules of the renewal reminder (OA §5). Hours
  09:00 to 20:00 IST. Recipients from the server's settings; no number in the repo. Who gets it is "Owner must
  decide" 8.
- The same claim is not sent twice for the same due date.

### G. Mails that come in (NEW DEPENDENCY: the server reading insurer mail)

**Nothing here exists today.** The server reads no mailbox (C-UX §0 "Not in scope", §5). It needs one of these from the
owner ("What is missing" 3):
- **forwarding:** the company mailbox forwards insurer and surveyor mail to an address the server reads; or
- **a mailbox login:** the server signs in to the company mailbox with an app password and reads only new mail.

Forwarding is the default. The server then sees only what is forwarded, not the whole mailbox.

1. **Matching (system does it by itself).** Every mail we send carries our claim reference in its subject. Replies
   keep it. The sent mail's message id is already stored (C-C §4.1 `sentMessageId`), so a reply that names it is
   matched for certain. Other mails are matched by the claim number, then by the bus registration with the insurer's
   sending address. A mail that matches one claim is put on that claim's timeline: from, date, subject, text.
2. **What is stored.** The sender, date, subject and text. **Attachments stay in the mailbox.** The claim shows "2
   attachments, in the company mailbox" and a link to the message there. A letter from an insurer can hold an ID copy,
   and the app holds no such file (§0.6).
3. **Mails not matched (person decides).** A mail that matches no claim, or two, goes on one list: "Insurer mails not
   matched". He picks the claim, or "not about a claim". The match teaches nothing automatically.
4. **The claim number (system offers, person confirms).** When a matched mail holds something that looks like a claim
   number and the claim has none, the claim shows "Claim number in the mail of {date}: {number}. Use it?" One press
   writes it. 51 past claims have none.
5. **The step (system offers, person confirms).** A matched mail moves the next step's owner back to us: "New mail from
   the surveyor. Read it and set the next step." It becomes an Inbox row (B).
6. **Reading the papers list out of a surveyor's letter** with AI, to fill "Papers asked", is a later slice (10, S8).
   Every reading would be checked by a person, as for bills (T-UX §5 on `/ai/bill`).

### H. Insurers (existing, Profile, Garage setup, Insurers)

Each insurer gains:
- **its standard paper list:** the papers it always wants. A default list ships, taken from the papers named in the
  index's next steps (Facts). The office corrects it per insurer ("What is missing" 2).
- **the addresses its mail comes from**, for matching (G1). Optional.
- **regional or divisional offices.** `UNKNOWN: does National Insurance (204 of 277 claims) handle our claims from one
  office or several? If several, a claim needs to say which office.`

Who edits Insurers stays as built: owner and supervisor (`garageSetup`); the office never (OA §6a).

### I. Bringing in the past claims (owner or office runs it)

**I1. Import (the owner or office runs it; we hand over the tool).**
1. The office exports the index sheet as an Excel file. It holds the 14 columns of Facts, "The sorted folder".
2. **Import past claims** (owner only, from Profile) takes the file. It reads every row and shows the check before
   anything is written:
   - how many rows, by group;
   - rows whose bus matches a bus in the list, by registration in the canonical form of OA §1;
   - rows whose bus is not in the list (a sold bus, most likely). They import with the registration as text;
   - rows with no bus, no date or no claim number. They import, marked as such;
   - rows that match a claim already in the app, by claim number or by bus and date. They are passed over, and listed.
3. **He chooses what to bring in:** the open claims, or all. Default: the open ones ("Owner must decide" 1).
4. **One press writes them.** Each row becomes a past claim (§0.5) with its status mapped to the steps, its amounts,
   its "paid on", and its Drive links. The "Next step" sentence becomes the claim's first follow-up note, marked "from
   the index sheet". Pages, papers count and "could not be printed" are kept as facts on the claim.
5. **Running it again writes nothing new** for a row already in.
6. **Status mapping.** Settled and paid: closed settled, with paid. Closed and rejected: closed as such. Old, no result
   found: closed as "no result", a new close reason, and reopenable ("Owner must decide" 9). Open: open, with the step
   its sub-state names (papers asked, survey, reported, investigation, dispute, approved).

**I2. Bring in the open claims: set a next step on each (one claim after another).**
Built like Fill in policies (N-UX §3.2). The office or supervisor walks the open past claims with no next step.
1. One claim at a time: the bus, insurer, claim number, age, status, the old "Next step" sentence, the Drive folder
   link.
2. He picks the next step, who it waits on, and the date. For "papers asked" he ticks which papers.
3. **Save and next.** Keyboard only: Tab through, Enter saves. **Skip** leaves it in the walk. **Stop** at any time.
4. 43 claims at about a minute each is under an hour (by design, not measured).

### J. One bus's claims (owner, supervisor)

1. From the bus sheet, a row: "Claims: {n}". It is drawn only when the bus has at least one claim. This reverses N-UX
   §5's drop of "This bus's claims", because the owner asked for it and 39 buses have 3 or more.
2. It opens the bus's claims, newest first: accident date, insurer, status, and claimed and paid if money is allowed.
3. Past claims for a registration not in the bus list are reached from the Claims record (K2), not from a bus sheet.

### K. The claims record: what the history teaches (owner)

Two lists, each its own screen, each answering one question.

**K1. "How does each insurer treat us?"** One row per insurer: claims; settled, rejected, closed, no result, open; median
days from accident to payment; paid as a share of claimed (only over claims with both figures, and saying how many);
money still open. Pressing an insurer opens its claims.

**K2. "Which buses keep having accidents?"** Buses in order of number of claims, most first. Each with its count, the
last accident date, and paid in total if money is allowed. Pressing one opens J. Year filters are not offered; the
list shows all years and says the span.

Both are computed on the device from the claim records (277 rows at most from the import, plus new ones).

## 4. Screens

"Cap" is what the screen declares. A screen that declares nothing opens for nobody. **`claimMoney`** and
**`claimWork`** below are names for the two decisions in "Owner must decide" 3 and 4. Stage 3 names the real
capabilities.

| Screen | The job it serves | Role (cap) | Must be on it | Must NOT be on it |
|---|---|---|---|---|
| **Claims** (existing list, changed) | Which claims need someone today, and what is the next step on each? | Owner, supervisor (`logIncident`), plus `claimWork` if the owner says | Totals (only with `claimMoney`); open claims in need order (A3); the next step on every row; search; closed below | Accidents not yet told (Inbox's); filters or tabs; amounts without `claimMoney` |
| **Inbox rows** (existing, changed) | What needs me today? | As B | One row per claim: due step, chase due, no next step; the import's counted row | A row per paper; amounts |
| **The claim** (existing sheet, changed) | Where does this claim stand, what is next, what papers are missing? | As Claims; Send needs `sendClaim` | Next step with Done and Change; papers with the missing count; steps including papers asked, investigation, dispute; matched mails; follow-ups; close; Drive link on a past claim | The contents of any ID paper; an upload for Aadhaar, PAN or cheque; amounts without `claimMoney`; the driver's score |
| **Next step** (new sheet) | Say what happens next, on whom, by when | As Claims | Step list plus Other; on whom; date; the proposed step pre-filled | A free-form stage; more than one step |
| **Papers asked** (new step sheet) | Write down what the insurer or surveyor asked for | As Claims | Who asked; letter date; the insurer's standard papers to tick; Other | File uploads of KYC papers |
| **One paper** (new small sheet) | Change one paper's state | As Claims | The five states; date and how for handed over | Any number from the paper |
| **Send papers** (new sheet) | Send the papers to the insurer or surveyor | Prepare: as Claims. Send: `sendClaim` | To (named); claim number and reference; ticked attachments; "following by hand" list; one Send naming the address | A KYC attachment; links to files; a second confirmation |
| **Chase** (new sheet) | Ask them for the status | As Send papers | What we wait for and since when; Send naming the address | Attachments |
| **Print checklist** (new page) | Send the originals by courier or by hand | As Claims | The claim, each paper, enclosed or not | Amounts; any paper's contents |
| **Insurer mails not matched** (new, only once G is set up) | Which claim is this mail about? | Owner, supervisor, plus `claimWork` | Sender, date, subject, a few lines; "this claim" picker; "not about a claim" | Attachments; mails already matched |
| **Import past claims** (new sheet) | Bring the index sheet's claims into the app, once | Owner only | The check (A to E in I1.2); open or all; one press; what was passed over | Editing rows; a write without the check |
| **Bring in the open claims** (new walk) | Give every open past claim a next step | As Claims | Claim N of M; the old next-step sentence; Drive link; the next-step fields; Save and next, Skip, Stop | Amounts; a summary between claims |
| **One bus's claims** (new) | What is this bus's claim history? | Owner, supervisor (`logIncident`) | Count; each claim with date, insurer, status; amounts only with `claimMoney` | Other buses |
| **Insurers' record** (new) | How does each insurer treat us? | `claimMoney` (default owner, supervisor) | Per insurer: counts by result, median days to pay, paid share with its base count, money open | Single claims' papers; driver names |
| **Buses by claims** (new) | Which buses keep having accidents? | Owner, supervisor (`logIncident`); totals only with `claimMoney` | Buses by claim count, last accident date | Driver names (a different question: who was driving) |
| **Insurers** (existing, changed) | Where does each insurer's mail go, what papers does it want, where does its mail come from? | `garageSetup` | As built, plus the standard paper list and the sending addresses | SMTP or mailbox credentials |
| **Job card** (existing, one prompt added) | Open a repair | `addJob` | For `logIncident` holders only: "Claim open, survey not done" | Any claim detail for a mechanic or the store |

## 5. Dropped

- **A second claims system.** No new store of "tracker claims" beside `claims`. A past claim is a claim (§0.5).
- **Holding Aadhaar, PAN or cancelled-cheque copies in the app.** Any uploaded file opens for anyone with its link
  (inventory `02 §4.5`; Review finding 4). They are tracked by state only until "Owner must decide" 2 changes it.
- **Copying the Drive papers into the app.** About 5,900 pages (Facts). The upload takes about 3 MB per file (T-C §0
  item 10), and the folders hold the KYC copies. The app keeps a link to each claim's folder instead.
- **A merged print PDF made by the server.** The index already has one per past claim. For new claims, joining many
  pictures inside one request risks the server's time limit (C-UX §6 "Time on the server"). A print checklist does
  the job of the cover sheet.
- **The free-text "Next step" as the record.** It is kept as a note on import. A chosen step with an owner and a date
  replaces it, because a sentence cannot be ranked or reminded.
- **"Quiet 14 days" as the main rule.** Replaced by the next step's date (B). Kept only for a claim with no date.
- **"One mail per claim"** (C-UX §5). Kept for the first notice only. Papers and chases may follow.
- **Auto-sending mail to an insurer or surveyor with no press.** Default only; "Owner must decide" 5.
- **Storing insurer mail attachments.** They stay in the mailbox (G2).
- **The driver reporting an accident from his phone.** Whether crew logins are live is not settled (inventory `02 §1`
  driver, "UNDETERMINED"). Photos already reach the supervisor on WhatsApp (C-UX §1). The supervisor logs it, as built.
- **Reading the bank statement.** There is no bank feed in the app. "Check the bank" is a prompt; a person writes paid.
- **Running a legal case** (tribunal, Ombudsman hearings, lawyer's dates). Only a "dispute" step and notes.
- **Third-party claims against us.** Out of scope, as in C-UX §0 and T-UX §0.
- **A per-insurer "quiet after" setting.** Still dropped (T-UX §5). The chain's chase gaps are one set, changeable in
  one place.
- **New screens in `/v2`.** Saathi Next only (§0.4).
- **Year filters, charts and trend lines** on the record screens. The owner asked for patterns, not a dashboard. The
  lists answer "which insurer" and "which bus".
- **Driver names on "Buses by claims".** Who was driving is a crew question with its own screens (crew performance).
  Past claims mostly do not name a driver anyway.
- **Asking for a claim number field on past claims without one.** 51 have none. They stay without until a mail or a
  call gives one.

## 6. Edge cases that matter here

- **Offline.** Next step, Done, paper states, papers asked, follow-ups and the walk all save offline and sync later, as
  claim steps do today (N-UX §6). Send papers, Chase, Import and matching need a connection, and say so in place.
- **A half-finished entry.** A next step needs a step and a date; "on whom" defaults to us. A papers-asked step needs
  at least one paper. The walk keeps each saved claim; Stop asks only if the current claim was touched (N-UX §3.2.5).
- **Two people at once.** Two people mark the same paper: the later state wins, both are in its history. Two people
  set a next step: the later wins, the earlier stays in history. Two people press Send papers: one mail goes, as for
  the first notice (C-UX §6).
- **The import meets a claim already in the app.** Matched by claim number, then by bus and accident date. Passed
  over and listed, never merged silently.
- **A past claim with no bus, no date or no claim number.** It imports. It shows "bus not stated" or "date not known".
  It is in no bus's history. Its age is unknown; it ranks with "no next step" until one is set. It is left out of the
  day counts in K1, which say how many were left out.
- **A bus re-registered, or a past bus not in the bus list.** The claim keeps the registration as text. "Buses by
  claims" groups by the canonical registration (OA §1).
- **A matched mail for a closed claim.** It goes on the claim, and the claim shows "New mail after closing", with
  Reopen. It is not reopened by itself.
- **A mail that names two claims.** It goes to "not matched" for a person.
- **The server has no SMTP, or no mailbox access.** Send says "Email is not set up on the server" (C-C `mail_not_set`).
  Every other part works: next steps, papers by hand, reminders. `UNKNOWN: is SMTP set on the live server? (N-UX §6)`
- **A role that must not see it.** Store, mechanic, crew manager, driver, conductor: no claim row, no prompt beyond
  the job card's note (shown only to `logIncident` holders), and the server sends them no claim. The office: nothing,
  unless "Owner must decide" 4. Amounts: only `claimMoney`, removed by the server, not only by the screen (C-UX §4:
  "a field withheld by a screen's discipline is not withheld").
- **The slowest machine in the office, at 1024 px.** The office gets the phone layout (§0.6). Claims draws about 300
  rows at most; the record screens count over the same. That is small next to the fleet fixture. Stage 2 measures the
  first draw and the walk's Save and next on the office PC. `UNKNOWN: nobody has timed Next on the office PC (N-UX §6).`
- **A large papers mail.** Files the mail server will not take are named before the press (C-UX §3B3). The rest go;
  what did not go stays "In the app", not "Handed over".
- **The import file is wrong** (a column missing or renamed). The check names the column and writes nothing.

## 7. How we will know it worked

The money number moves slowly. A claim takes 102 days to pay at the median (Facts). The office makes about 35 to 45
claims a year (Facts, accident years 2022 to 2026). So the first honest reading of the paid share is **about six
months after release**, and even then it rests on 10 to 20 claims. The faster numbers below say earlier whether we are
on the way.

| Number | Today (Facts) | Target | Read from |
|---|---|---|---|
| **Paid as a share of claimed**, new claims (accident after release) with both figures | 38% (40 past claims) | Higher. No target figure, because depreciation and excess move it too. Read with the approval notes beside it | Claim records: estimate and paid |
| Same, per insurer | Not known per insurer | National Insurance read on its own (204 of 277) | Insurers' record (K1) |
| **Open claims at "papers asked"** | 18 | Down by half within 3 months of the walk (I2) | Claims, by stage |
| **Days from "papers asked" to every asked paper handed over** | Not recorded anywhere | Median 7 days or less | Paper states |
| Claims that end with no result | 60 of 277 (22%) | 0 among new claims | Close reasons |
| Days from accident to payment, new claims | median 102 | Lower | Claim records |
| Open claims over a year old | 12 | Each has a next step and a chase date | Claims |
| **Open claims with a next step and a date** | 0 (it is free text today) | All 43 within 2 weeks of import; then all, every week | Claims, "no next step" count |
| New claims with a claim number within 7 days of the notice | Not known; 51 past claims never got one | All | `claimNoAt` minus the notice |
| Insurer mails matched by the system (once G exists) | No mail is read | 8 in 10 or better | Matched vs not matched |
| Taps from an Inbox row to papers sent | Not possible | 3 (row, Send papers, Send) when the papers are in the app | Counted in a browser |
| People who used the claims screens in a week | 0 | Whoever follows up claims, every working day | "Who opened what" |

**How we read whether the paid share moved.** Compare new claims against the 40 past claims, per insurer, and only
claims with both figures. Write down the count beside every share. If after six months fewer than 10 new claims are
paid, say "too few to tell" rather than a number.

---

## 8. Owner must decide

Each has a safe default. Building starts with the defaults.

1. **Import: which claims, and who runs it?** All 277, or only the 43 open? **Default:** the 43 open first, from the
   index sheet exported to Excel, through Import past claims, pressed by you. The other 234 follow once you have seen
   the 43 in the app. They power the insurer and bus history (K1, K2), which shows "history not imported" until then.
2. **Aadhaar, PAN and cancelled-cheque copies.** May they ever be kept in the app? That needs `/uploads` to require a
   login first: a separate change that touches every photo link in both apps (inventory `02 §4.5`; Review finding 4).
   **Default:** no. The app tracks them as "in the office" and "handed over", and the papers mail lists them as
   following by hand.
3. **Who may see claim money** (claimed, approved, paid) **and the history** (Insurers' record, Buses by claims totals)?
   **Default:** owner and supervisor, the people who see claims today.
4. **Should the office work claims** (next steps, papers, the walk, mails not matched)? Today it sees no claims at all
   (N-UX §3.0). **Default:** no. If yes, the safe form is without money and without Send.
5. **May chase mails go to an insurer or surveyor by themselves**, on their date, with no press? **Default:** no. The
   mail is ready; a person presses Send.
6. **The chain of next steps and its chase gaps** (D4). **Default:** as in D4. One place to change them.
7. **May the app keep links to the private Drive claim folders?** Google checks who opens them, not the app.
   **Default:** yes, shown only to people who see claims.
8. **Who gets the daily WhatsApp claims message, and at what time?** **Default:** the same numbers as the insurance
   reminders (OA §5: owner and office), once a day at 10:00 IST.
9. **The 60 old claims with no result.** Close them as "no result", or reopen them to chase? Some may still be money
   owed. **Default:** close as "no result", each reopenable; reopened ones join the walk (I2).
10. **May the server read insurer mail at all?** By forwarding to an address the server reads, or by signing in to the
    company mailbox. **Default:** forwarding only, and not built until you set it up.

## 9. What is missing

| What | From whom | Why | Blocks |
|---|---|---|---|
| 1. Each insurer's claim address (and any agent to copy), entered in Insurers | Owner or office | No mail of any kind can be sent without it. No insurers are set up today (N-UX §2) | S5, S6 sends |
| 2. The standard paper list per insurer, starting with National Insurance and Oriental (244 of 277 claims) | Whoever follows up claims | The paper list starts from it. A default ships, built from the index's next steps | Nothing; improves S2 |
| 3. Mailbox access: forwarding of insurer and surveyor mail to an address we give, or a mailbox with an app password | Owner | Reading incoming mail does not exist. Matching and the claim-number offer depend on it | S7 |
| 4. The index sheet exported as an Excel file, and his answer to "Owner must decide" 1 | Owner or office | We cannot open the Drive folder. The import reads only the file he gives it | S3 run (not its build) |
| 5. Who follows up claims today, and how (mail, phone, agent) | Owner | Decides who holds `claimWork`, and whether the office needs it. Open since T-UX §2 | S1 roles |
| 6. Whether insurers accept a repair cost statement made from our job cards, or only the garage's invoice | Whoever follows up claims | Decides whether the app makes a cost statement or only attaches bill pictures | Part of S2 |
| 7. Whether SMTP is set on the live server, and the company mailbox it sends from | Whoever deploys, with the owner | Every outgoing mail depends on it (C-C §7.1; N-UX §6 UNKNOWN) | S5, S6 |
| 8. A Meta-approved WhatsApp template for the daily claims message, and the recipients | Owner (Meta account) | Business-initiated WhatsApp needs an approved template (OA §5). Approval takes Meta's time, not ours | S6 WhatsApp part |
| 9. The bus list cleaned up (the 9 running buses with no record; the repeats) | Office, per OA §1 | Past claims match buses by registration. 110 buses appear in the claims; about 105 records are live | Better matching in S3; not a blocker |
| 10. Three to five sample insurer mails, with no ID papers attached | Owner | To tune matching to how these insurers write subjects and claim numbers | S7 quality |
| 11. Answers to the `UNKNOWN`s: repair before survey; one or several National Insurance offices; who checks the bank | Owner or whoever follows up | Each changes one prompt or one field | Small |
| 12. PR #25 merged | Owner | Everything here builds on it | All |

## 10. Slices and ETAs

**These are estimates.** The base: the PR #25 Saathi Next screens, 6 slices, took about 2 days with one developer and
AI agents. Each slice below includes its stage 2 notes, build, tests and its own review pass. Days are working days.
**What would move them:** late owner answers (marked), insurer mail that is hard to match, Meta's template approval,
SMTP not set on the live server, and the office PC being slower than the fixture (nobody has timed Next there).

OMD = "Owner must decide" (section 8). "Missing" = section 9.

| # | Slice | What ships | Size | Waits on |
|---|---|---|---|---|
| S1 | **Next step and the "today" order** | Next step on every claim (D1, D4); Claims in need order (A); Inbox rows change (B); desk sidebar Claims | 2 days | PR #25 merged. Uses defaults for roles (OMD 3, 4) |
| S2 | **Papers** | Papers asked, investigation, dispute steps (D2); the paper list with states and sources (D3); the job-card survey prompt (C4); default standard list | 2 days | Nothing. Improves with "missing" 2 and 6 |
| S3 | **Past claims and the import** | Past claims without an accident (§0.5); Import past claims with its check (I1); Bring in the open claims walk (I2); "no result" close | 2.5 days | Build: nothing. **Running it: owner (OMD 1, 9; missing 4)** |
| S4 | **History** | One bus's claims (J); Insurers' record (K1); Buses by claims (K2) | 1.5 days | **OMD 3** (default works). Useful only after the import |
| S5 | **Papers mail and print checklist** | Send papers (E1); print checklist (E3); surveyor addresses | 2 days | **Missing 1 and 7** to send for real; buildable before |
| S6 | **Chasing and the daily message** | Chase mail (E2); daily WhatsApp claims message (F) | 1.5 days | **OMD 5, 8; missing 8** (Meta template) |
| S7 | **Insurer mail in** | Reading forwarded mail; matching (G1 to G5); Insurer mails not matched | 3 to 4 days | **OMD 10; missing 3 and 10.** The least certain estimate here |
| S8 | **AI reading of surveyor letters** (optional) | Papers asked filled from a letter, checked by a person (G6) | 1.5 days | S7, and the owner wanting it after S7 is measured |
| (P) | **`/uploads` behind a login** (only if OMD 2 is yes) | Every uploaded file needs a session to open; the R2 public bucket replaced | 2 to 3 days, and touches both apps | **OMD 2.** Its own pipeline run, not part of this feature |

**Order and totals.** S1 to S3 is the first useful release: every open claim has a next step, the papers are tracked,
and the 43 are in. About **6.5 working days** after PR #25 merges. S1 to S6 is about **11.5 days**. With S7, about
**15 days**. S8 and P are extra.

**Smallest useful first.** S1 alone already answers "which claims need someone today" for any claim in the app. With
0 claims live today it shows nothing until S3's import is run, so S1 and S3 should ship together if the owner wants
something to see in the first week.

---

## The three things in this doc most likely to be wrong

1. **The chain of next steps and its chase gaps (D4).** They are read from the index sheet's themes and the usual order
   of an Indian motor claim. Nobody at the office has confirmed them. If the order or the gaps are wrong, the Inbox
   will nag on the wrong day and people will learn to ignore it.
2. **That papers, not the insurer's own cuts, explain the 38%.** The data shows where claims stopped, not why the paid
   amount was low on the 40 that paid. If depreciation and excess explain most of the gap, this feature will speed up
   claims and close more of them, but the paid share may barely move. Section 7 says to read it per insurer, with the
   count, after six months.
3. **Who works claims.** The design assumes one person follows up claims at the office desk. If it is really an agent
   outside the company, or the owner on his phone, the office walk, the desk sidebar and the default roles serve the
   wrong person.
