# Claims tracker in Saathi Next (UI, stage 2)

Slug `claims-tracker`. 2026-12-17. Branch `feature/claims-tracker-plan`, on top of `feature/insurance-tracker` (PR #25, not
merged; its Saathi Next screens are "today" here). Input: `claims-tracker-ux.md` (stage 1). Output for stage 3: this file.
Its last section is the build slices.

> **DRAFT for the owner.** The owner asked to receive the UX and the UI together by 19 Dec. The main session signed off
> the UX doc **for UI drafting only**, so this spec goes to the owner with it, as a draft. Nothing here is approved to
> build until the owner has read both. Every "Owner must decide" item is drawn at its safe default (section 0).

**What wins when two documents disagree.** The UX doc; then `insurance-tracker-next-ui.md` (called **N-UI** below) for
anything a claim sheet does that is not said here; then `insurance-tracker-owner-answers.md`; then `saathi-next-gaps-ui.md`
and `saathi-next-error-states.md`. Section numbers like "UX A3" point into the UX doc.

**What was checked, and what was not.** Read: `next/kit.js`, `next/app.js`, `next/desk.js`, `next/sheets/claims.js`,
`next/sheets/insurance.css`, `next/tokens.css`, `next/icons.js`, `next/screens/inbox.js` (kinds and bands),
`next/screens/fleet.js` (the bus sheet's `busTop` slot), `next/screens/jobcard.js` (`newJob`), `next/sheets/importxl.js`
(its file reader), `next/sheets/passes.css` (its print pattern), `v2/caps.js`. The stylesheet in 1.4 was run through
`scripts/check-floor.py` (result in 1.4). **Nothing here has been drawn in a browser, and no time has been measured.** The
UX doc asks stage 2 to time the first draw and the walk's Save and next on the office PC; that is not possible before
there is code, so it is a build-slice check (section 11). The two design skills the agent definition names
(`emil-design-eng`, `awwwards`) are not installed in this session and were not used. `.superpowers/claims-plan/facts.md`
was not opened; every number below is a count the UX doc already quotes.

**Privacy, in every part below.** Aadhaar, PAN and cancelled-cheque copies are papers with a state, never a file. No
field, example or word holds an ID number of any kind. Buses in examples are made up (`XX90 OK 0080`, `XX90 OK 0114`), and
so are people (R. Mehta, surveyor).

---

## 0. The owner's decisions, drawn at their defaults

| UX 8 | Drawn as | If the owner chooses otherwise |
|---|---|---|
| 1. Import which claims | The import's choice starts on "The open ones"; the record screens say "history not imported" until all are in | "All" as the default: one word changes (`on:` of the segmented control); nothing else |
| 2. KYC copies in the app | Aadhaar, PAN, cheque: no file box anywhere, states "In the office", "Asked for", "Handed over", "Not needed" only | A file box on those three rows and an "In the app" state for them, after `/uploads` needs a login (its own pipeline run) |
| 3. Who sees money and history | `claimMoney` = owner, supervisor. Without it: no totals strip, no amounts on rows, no "How each insurer treats us" row | A third role gets the cap; the screens already branch on it, no layout change |
| 4. Office works claims | `claimWork` = owner, supervisor. The office has no Claims row, no Inbox claim rows | Office gets `claimWork`: Claims row on the office's phone and desk, without totals and without Send (they lack `claimMoney` and `sendClaim`) |
| 5. Chase without a press | The Chase sheet opens ready; a person presses Send | The server sends on the date; the Inbox chase row becomes "Chased {date}" and opens the claim, and the Chase sheet stays for a chase by hand |
| 6. Chain and gaps | Drawn from `ClaimRules`' one table; no screen edits it | A "Chase gaps" sheet under Garage setup: not designed here |
| 7. Drive folder links | Drawn on a past claim, for who sees claims, as a plain link that Google checks | No link drawn; the row says "Papers are in the Drive folder" with no address |
| 8. WhatsApp recipients and time | No screen: recipients are server settings | No screen either way |
| 9. The 60 "no result" claims | Closed as "No result", each with Reopen; a reopened one joins the walk | Opened instead: they come in as open past claims with no next step, and the walk's count grows by 60 |
| 10. Reading insurer mail | Everything in UX G is drawn but stays hidden until the server says mail-in is set up | Not built: S7 and S8 drop, nothing else changes |

---

## 1. The look: what is reused, what is new

Nothing here is a new look. Every sheet is a `Kit.sheet`, every list a `Kit.group` of `Kit.row`, every button a
`Kit.button`, every choice a native `select` (`.in-sel`) or `Kit.segmented`, every pick from a long list a `Kit.picker`.

### 1.1 Tokens

All from `next/tokens.css`. **No new token.** Spacing in px from the set the kit uses (2, 4, 6, 8, 10, 12, 14, 16, 22).

| Kind | Tokens used here |
|---|---|
| Surface | `--bg`, `--surface`, `--fill`, `--track` |
| Ink | `--ink`, `--text-2`, `--text-4` (disabled) |
| Action | `--action`, `--on-action` |
| Lines | `--hairline`, `--border-card` |
| State as text, 12 to 15 px | `--age-warn` (due today, missing papers), `--age-old` (late). Not `--amber` or `--red` as text: N-UI 1.1 worked out `--amber` on `--bg` at 3.5:1 |
| State through the kit | badges `k-b-red`, `k-b-amber`, `k-b-green`, `k-b-blue`, `k-b-grey`; icon tiles `k-t-*` |
| Type | `--fs-11`, `--fs-12`, `--fs-13`, `--fs-14`, `--fs-15`, `--fs-20` |
| Radius, shadow | `--r-pill`, `--r-12`, `--sh-card` |
| Motion | `--d-base`, `--e-out` (the import's bar only); the kit's own everywhere else |
| Print | `--ink`, `--surface`, `--font` |

### 1.2 Icons

All exist in `next/icons.js`: `doc` (papers, claims), `clock` (waiting), `check-circle` (done), `warning`, `print`,
`chat` (a mail that came in), `bus`, `lock`, `cloud-off`, `search`, `plus`, `chevron`, `close`, `back`. **None is added.**
No state is told by colour alone: every badge and tile has words beside it.

### 1.3 Existing classes reused by name

From `insurance.css`: `in-counts`, `in-counts-3`, `in-count`, `in-count-n`, `in-count-l`, `in-two`, `in-sel`, `in-form`,
`in-chips`, `in-warn`, `in-warn-bad`, `in-walk`, `in-last`, `in-bus`, `in-bus-r`, `in-bus-l`, `in-drive`, `in-facts`,
`in-file`, `cl-att-i`, `cl-tick`, `cl-mail`, `cl-more`, `cl-send`, `cl-send-b`. From `sheets.css`: `sh-stack`, `sh-wrap`,
`sh-fact`, `sh-err`. From `passes.css`: `gp-kv`. From `owner.css`: `n4-card`. From `counter.css`: `me-text`. From
`floor.css`: `fl-icard`, `fl-iname`, `fl-iwhat`, `fl-ibtns`, `fl-ib`, `fl-warn` (via `jobcard.js`). Do not copy them under
a new name.

### 1.4 New CSS: one file, `next/sheets/claimwork.css`

Prefix `ck-`. New only where nothing exists: the due tones, the next-step card's two variants, the missing-papers line, a
struck-off paper, the import's counts and bar, the record's second line of facts, the walk's old sentence, and the print.
Copy it as it stands.

```css
/* Saathi Next -- the claims tracker. Prefix ck-. Colours only as tokens.
   Everything else is the kit's (k-), the shared sheet pieces (sh-), insurance.css (in-, cl-) and floor.css (fl-icard). */

/* a due date, as text: today, late */
.ck-today { color: var(--age-warn); font-weight: 600; }
.ck-late { color: var(--age-old); font-weight: 600; }

/* the next-step card: an fl-icard at the top of the claim */
.ck-next { margin-top: 0; margin-bottom: 12px; }
.ck-next .fl-iname { overflow-wrap: break-word; }
.ck-next .fl-iwhat { overflow-wrap: break-word; }
.ck-next .fl-ibtns.ck-one { grid-template-columns: minmax(0, 1fr); }
.ck-next .fl-ib { border: 0; font-family: inherit; cursor: pointer; }
.ck-next .fl-ib.ck-go { background-color: var(--action); color: var(--on-action); }
.ck-next .fl-ib:focus-visible { outline: 2px solid var(--ink); outline-offset: 2px; }
.ck-next-none { border-style: dashed; border-color: var(--text-4); }
.ck-prop { display: block; margin-bottom: 2px; font-size: var(--fs-11); line-height: 14px; font-weight: 600; color: var(--text-2); text-transform: uppercase; letter-spacing: 0.4px; }

/* "Missing for this claim: 3" */
.ck-miss { margin: 0 4px 8px; font-size: var(--fs-13); line-height: 18px; font-weight: 600; color: var(--age-warn); }

/* a paper struck off as not needed */
.ck-struck .k-row-title { text-decoration: line-through; color: var(--text-2); }

/* a count at the right of a row (the import's check, the record) */
.ck-n { font-variant-numeric: tabular-nums; font-weight: 600; color: var(--ink); }

/* the record's second and third lines of facts under a row's sub */
.ck-facts { display: block; margin-top: 2px; font-size: var(--fs-12); line-height: 16px; color: var(--text-2); white-space: normal; }

/* the walk: the index sheet's old "next step" sentence inside the claim card */
.ck-old { margin-top: 8px; padding-top: 8px; border-top: 1px solid var(--hairline); font-size: var(--fs-13); line-height: 18px; color: var(--ink); overflow-wrap: break-word; }
.ck-old-l { display: block; font-size: var(--fs-11); line-height: 14px; font-weight: 500; color: var(--text-2); }

/* the import writing: a bar that fills */
.ck-bar { height: 6px; margin: 10px 4px 0; border-radius: var(--r-pill); background-color: var(--track); overflow: hidden; }
.ck-bar > i { display: block; height: 100%; background-color: var(--action); transform-origin: 0 50%; transform: scaleX(0); transition: transform var(--d-base) var(--e-out); }

/* the print checklist: drawn on the body, never inside the sheet (the passes.css pattern) */
.ck-print { display: none; }
@media print {
  @page { size: A4 portrait; margin: 14mm; }
  html, body { height: auto; overflow: visible; background-color: var(--surface); }
  body > * { display: none !important; }
  body > .ck-print { display: block !important; color: var(--ink); font-family: var(--font); font-size: var(--fs-13); line-height: 18px; }
  .ck-print h1 { margin: 0 0 4mm; font-size: var(--fs-20); line-height: 26px; }
  .ck-print .gp-kv { margin-bottom: 6mm; }
  .ck-print table { width: 100%; border-collapse: collapse; }
  .ck-print th, .ck-print td { padding: 2mm; border: 1px solid var(--ink); text-align: left; vertical-align: top; }
  .ck-print .ck-box { display: inline-block; width: 4mm; height: 4mm; border: 1px solid var(--ink); }
  .ck-print .ck-sign { margin-top: 10mm; }
  .ck-print tr { page-break-inside: avoid; break-inside: avoid; }
}

@media (prefers-reduced-motion: reduce) { .ck-bar > i { transition: none; } }
:lang(hi) .ck-miss, :lang(hi) .ck-old { line-height: 22px; }
:lang(hi) .ck-facts { line-height: 20px; }
```

**Floor check, run 2026-12-17.** This block saved alone to a scratch file: `scripts/check-floor.py` exit 0, "within the
Chrome 109 floor". With one `color-mix()` line added: exit 1, the line named. (On this Windows PC the script needs
`PYTHONIOENCODING=utf-8`, or it dies printing its own box characters, which reads as a failure that is not one.)

### 1.5 Widths

The same three as N-UI 1.5, and every screen below says what it does at each.

| | What he gets |
|---|---|
| **360 px phone** (driver, supervisor) | A list fills 316 px inside the gutters; so does a sheet's body (22 px each side). Every layout below is drawn for this first |
| **1024 to 1279 px office PC** | The phone layout in a centred column of at most 600 px (`--phone-max`), tab bar at the bottom. No sidebar, no panes. Sheets are 600 px; a form gets 556 px. Every job works by keyboard alone |
| **1280 px and up** (owner, supervisor at a desk) | The desk: sidebar 220, list 400, detail the rest (660 px at 1280, 746 at 1366). Reading opens in the detail pane. A form opens over the page as a 600 px sheet (`modal: true`) |

---

## 2. The parts every sheet here shares

### 2.1 Already in the code, used as they are

From PR #25, in `next/kit.js` and `next/app.js`, with N-UI 2.1 to 2.3 and 2.7 to 2.9 as their rules: `handle.clean()`,
`handle.dirty()`, `handle.ask()`, `Kit.sheet.depth()`, `App.onData(fn)`, `App.swap(h, name, args, opts)`, the desk pane's
handle with the same names and `pane: true`. **Nothing is added to the kit or the frame.** In short, and binding:

- **Redraw on a sync.** A list or a read-only body is drawn again, scroll kept, only if its string changed. A field, a
  form, or the walk is never redrawn because a sync landed. A sheet subscribes with `App.onData` in `onOpen`, drops its
  old subscription first, and unsubscribes in `onClose`.
- **States.** Every sheet has N-UI 2.7's table: not permitted (lock), loading (nothing for 150 ms, then
  `Kit.skeleton(4)`), could not read (`Kit.error`, wins over loading), gone, offline, saving, saved, not saved, waiting to
  be sent, half-filled. Only what differs is written again below.
- **Keyboard.** Enter in a one-line box presses the primary (not in a textarea, select, tick box, or file box; not while
  `ev.isComposing`; not on `ev.repeat`). **Except** Send papers and Chase: a mail cannot be taken back, so Enter there only
  leaves the field (N-UI 4.8's rule for the first notice). Escape closes the top sheet through the kit. Tab stays in the
  sheet. On a touch screen the focus stays on the title on open.
- **Pressed, disabled, size.** `aria-disabled`, never `disabled` (the reason stays reachable); a press on a disabled
  control shakes it and toasts its reason (the kit does this). Rows at least 48 px, fields 52, footer buttons 52, chips that
  are a form's answer 44 (`.in-chips`). Two controls never touch: 8 px or a hairline between them.

### 2.2 No number before the data is read

`NextClaims.number(ctx)` answers how many open claims need someone today (UX A3 groups 1, 2 and 3, the same count the
list heads add up to), or `null`. It is `null` until `claims`, `claimnotes`, `incidents` and `meta` have each been read,
none of them is in `Cache.unread()`, and `Sync.info().lastSyncAt` is set. `null` draws no number: no sidebar count, no
sub-line count. **A 0 is only drawn from a list that was read.** Amounts follow the same rule: a total with nothing in it is
"-", never "₹0". In the record screens a median over no claims is "-" with its base count "(0)".

### 2.3 Words: codes in, words out

`ClaimRules` answers in codes. `next/insurewords.js` (`InsureWords`) gains the functions below, and is still the one file
that turns claim codes into words. It decides nothing.

| Function | From | To |
|---|---|---|
| `step(code, other)` | a next-step code (2.6) | its sentence; for `other`, what was typed |
| `who(code)` | `us`, `insurer`, `surveyor`, `investigator`, `lawyer`, `garage` | `ckWhoUs` and so on |
| `nextLine(ns, today)` | a next step `{ code, other, who, date }` | `{ line, tone }`: on us "On us · due 20 Dec" (`ckDue`), today `ckDueToday` amber, late `ckLate` red; on them "Surveyor · chase on 22 Dec" (`ckChaseOn`), chase come `ckNoAnswer` amber |
| `badge(ns, today)` | the same | `{ text, tone }` for a list row's right: `ckBLate` red, `ckBToday` amber, `ckBChase` amber, `ckBOn` grey (on them, not due), `ckBNone` amber (no next step) |
| `paper(code)` | a paper code (2.7) | its name |
| `paperState(p)` | `{ state, by, date, how, why, source }` | `{ badge: { text, tone }, sub }` (2.7) |
| `pastStatus(code)` | an imported sub-state | `ckStReported`, `ckStPapers`, `ckStSurvey`, `ckStInvest`, `ckStDispute`, `ckStApproved` |
| `record(row)` | a K1 or K2 row of `ClaimRules` | its lines, with every share and median followed by its base count |

**Words registered whole.** A sentence is one id with placeholders, never glued from pieces. A word id carried from PR
#25 keeps its text exactly; changed text means a new `ck` id. Two files may register the same id with the same text; a
different text throws at load, which is the tripwire (N-UI 8).

### 2.4 Who may: deny by default

`claimWork`, `claimMoney` and `importClaims` are the UX's names for its decisions 3 and 4; stage 3 adds them to
`v2/caps.js` (backend). Until they exist, everything gated on them draws for nobody, which is the intended failure.

| Cap | Default holders | Gates |
|---|---|---|
| `logIncident` (exists) | owner, supervisor | Claims list, the claim, one bus's claims, buses by claims, the job card note |
| `claimWork` (new) | owner, supervisor | Next step, Done, papers asked, one paper, investigation or dispute, the walk, mails not matched |
| `claimMoney` (new) | owner, supervisor | Totals strip, amounts on any row, the estimate / approved / paid steps' amounts, How each insurer treats us |
| `sendClaim` (exists) | owner, supervisor | Send on Send papers and on Chase |
| `importClaims` (new) | owner | Import past claims |
| `garageSetup` (exists) | owner, supervisor | Insurers (paper list, mail-from addresses) |

Every sheet function tests its cap first and draws the lock; every act that writes tests it again at the moment of the
write (`mayWrite` in `claims.js`). The server strips amounts for a reader without `claimMoney` (UX 6); the screen never
relies on its own discipline for that, and draws "-" if an amount is missing, never "₹0".

### 2.5 A claim is named by `claimId`

Today `claim` takes `{ incidentId }`. A past claim has no accident record (UX 0.5). So:

- `claim` takes `{ incidentId }` (as today) **or** `{ claimId }`. For a logged claim, `claimId` is `cl-<incidentId>`
  (C-C 4.1). How a past claim's id is made is stage 3's (UX 0.5).
- **Every new sheet takes `{ claimId }`**, never `incidentId`.
- A claim with no bus is titled `ckNoBus` "Bus not stated"; no date, `ckNoDate` "date not known".

### 2.6 Next-step codes and who they wait on

Owned by `ClaimRules` (one table, UX OMD 6); listed here so the words have something to name. The select shows them in
this order.

| Code | Word | Usual "on" |
|---|---|---|
| `tell` | `ckSTell` Tell the insurer | us |
| `claimNo` | `ckSClaimNo` Get the claim number | insurer |
| `survey` | `ckSSurvey` Get the survey done | surveyor |
| `finalSurveyor` | `ckSFinal` Find the final surveyor | insurer |
| `handOver` | `ckSHandOver` Hand over the papers asked for | us |
| `bills` | `ckSBills` Send the repair bills, invoice and receipt | us |
| `reinspect` | `ckSReinspect` Fix a reinspection date | surveyor |
| `report` | `ckSReport` Get the surveyor's report or the insurer's decision | insurer |
| `originals` | `ckSOriginals` Courier the originals | us |
| `status` | `ckSStatus` Ask for the status | us |
| `discharge` | `ckSDischarge` Sign the discharge voucher | us |
| `bank` | `ckSBank` Check the bank for the payment | us |
| `settle` | `ckSSettle` Close as settled | us |
| `dispute` | `ckSDispute` Dispute: lawyer, grievance or Ombudsman | lawyer |
| `investigator` | `ckSInvest` Deal with the investigator | investigator |
| `other` | `ckSOther` Something else... (then typed, 120 characters) | us |

### 2.7 Paper codes and states

Codes: `policy`, `fitness`, `permit`, `roadTax`, `puc`, `rc`, `licence`, `photos`, `bills`, `receipt`, `surveyReport`,
`fir`, `claimForm`, `discharge`, `aadhaar`, `pan`, `cheque`, `originals`, `other` (typed, 60 characters).

| State | Badge (tone) | Sub | Who sets it |
|---|---|---|---|
| `app` In the app | `ckPInApp` (blue) | `ckFrom` "From {source}", source one of `ckSrcPolicy`, `ckSrcBus`, `ckSrcCrew`, `ckSrcPhotos`, `ckSrcJobs` | The system only. Never offered for `aadhaar`, `pan`, `cheque` |
| `office` In the office | `ckPOffice` (grey) | `ckPOfficeSub` "We hold it on paper" | A person; the system for `rc`, and for KYC when a list starts |
| `asked` Asked for | `ckPAsked` (amber) | `ckPAskedSub` "Asked by the {who}, letter of {date}" | A papers-asked step |
| `given` Handed over | `ckPGiven` (green) | `ckPGivenMail` "By mail from the app, {date}" / `ckPGivenHand` "By hand, {date}" / `ckPGivenCourier` "By courier, {date}" / `ckPGivenOwnMail` "By mail outside the app, {date}" | A person; the system after Send papers |
| `none` Not needed | `ckPNone` (grey), row struck through (`.ck-struck`) | `ckPNoneSub` "Struck off: {why}" | A person |

A paper that was asked for and is also held keeps "Asked for" until handed over; its sub then reads `ckPAskedHeld` "Asked
for. In the app, ready to send". The missing count is papers in state `asked`.

---

## 3. Where it lives

| Place | Change | File |
|---|---|---|
| **Desk sidebar** | New item after `money` for the owner, after `insurance` for the supervisor: `{ id: 'claims', screen: 'claimDesk', word: 'ckDesk', icon: 'doc', roles: ['owner','supervisor'], caps: ['logIncident','claimWork'], sec: { owner: 'money', supervisor: 'fleet' }, urgent: true }`. `countOf` asks the screen's `count`, as it does for `inbox` and `insurance` (one more id in that test). `urgent` gives the dark pill: the number is work | `desk.js` |
| **Desk screen** | `App.screen('claimDesk', { word: 'ckDesk', icon: 'doc', render, count })`. Its body is the Claims list's (4.1), drawn by the same function | `sheets/claims.js` |
| **Owner's phone, Money** and **supervisor's Money segment** | The existing `moneyMore` row "Insurance claims" stays. Its sub becomes `ckSlotSub` "{n} need someone today" when `number` is above 0, else `csCountOpen` or `csNoOpen` as today. Its title is no longer `null` before the first told claim when a past claim exists | `sheets/claims.js` |
| **Bus sheet** | A `busTop` slot entry: icon `doc`, title `ckBusRow` "Claims: {n}", chevron, opens `claimsOf` with `{ busId }`. Cap `logIncident`. Title `null` (not drawn) when the bus has no claim | `sheets/claimrecord.js` |
| **Profile** | A row `ckImportRow` "Import past claims", icon `doc`, chevron, control `profile-claim-import`, opens `claimImport`. Only `importClaims` | `screens/profile.js` |
| **Insurers** | Two groups added (4.16) | `sheets/insurers.js` |
| **New job card** | One note after the bus is chosen (4.17) | `screens/jobcard.js` |
| **Inbox, Today** | Four kinds change, one is added (4.2) | `screens/inbox.js` |

**The office.** Nothing at the default (OMD 4). If the owner says yes, the office gets the same sidebar item and a row on
its People screen's `peopleTop` slot; nothing else is drawn differently.

**Names.** One screen: `claimDesk`. New sheets, thirteen: `claimNext`, `claimAsked`, `claimPaper`, `claimEscalate`,
`claimSendPapers`, `claimChase`, `claimPrint`, `claimMailsIn`, `claimImport`, `claimWalk`, `claimsOf`, `claimInsurers`,
`claimBuses`. Changed: `claims`, `claim`, `claimStep`, `insurer`, `newJob`. Over the page at every
width (`modal: true`): `claimNext`, `claimAsked`, `claimPaper`, `claimEscalate`, `claimSendPapers`, `claimChase`,
`claimPrint`, `claimImport`, `claimWalk`. In the detail pane at the desk: `claims`, `claim`, `claimsOf`, `claimInsurers`,
`claimBuses`, `claimMailsIn`.

**Taps** (counted from these layouts, not in a browser):
- Which claims need me: desk 1 (sidebar); phone 2 (Money, Insurance claims).
- Write the next step from an Inbox "no next step" row: 2 (row opens `claimNext` with the proposal filled in, Save).
- Mark a step done and take the proposal: 2 (Done, Use this) when the step has no fact to write; 3 when it has (Done, Save
  in its step sheet, Use this).
- Papers sent from an Inbox row when they are in the app: 3 (row, Send papers, Send), the UX 7 target.
- Chase from an Inbox chase row: 2 (row opens `claimChase`, Send).
- One past claim in the walk, by keyboard: step, Tab, who, Tab, date, Enter.

---
## 4. Screens and sheets

Each: what is drawn top to bottom at 360 px; the office PC; the desk; states that differ from 2.1; keys; redraw; what it
writes. Names in backticks that start with `ck`, `cs`, `pc`, `po`, `cl`, `in`, `sh`, `att` are word ids; their text is in
section 8. "Row" is `Kit.row`, "group" `Kit.group`, "button" `Kit.button`. `ClaimRules` function names are indicative: the
backend lead owns them, and the frontend only ever asks them.

### 4.1 Claims (`claims` sheet; `claimDesk` screen at the desk), changed

One function draws both: `NextClaims.listBody(el, ctx, frame)`, `frame` = `'sheet'` or `'desk'`. Data:
`ClaimRules.workList(read, now)`, once per draw. It answers the four groups of UX A3 in order, already sorted, and the
closed list. No sort happens in `next/`.

Title `clRow`, sub `ckSubNeed` "{n} need someone today", or `csNoOpen`, or `poAsOf` offline. `detent: 'large'`.

**360 px, top to bottom**

| Part | Drawn with | Words, data |
|---|---|---|
| 1. Totals | Only with `claimMoney`. `.in-counts.in-counts-3`, three spans, as today: `csClaimed`, `csApproved`, `csReceived`; "-" for nothing | Over open claims |
| 2. What totals leave out | `k-foot` lines as today: `csNoAmount`, `csCashless`. Only with `claimMoney` | |
| 3. Mails not matched | Only once mail-in is set up (S7) and the count is above 0. Group, one row: icon `chat` amber, title `ckMailsInRow` "Insurer mails not matched ({n})", chevron, opens `claimMailsIn`. Cap `claimWork` | |
| 4. The walk | Only for `claimWork`, only when open past claims with no next step exist. Button primary, icon `plus`, control `ck-walk-start`: `ckWalkN` "Give {n} past claims a next step". Not drawn at 0 | n from `ClaimRules.walkList` |
| 5. Search | `Kit.search({ id: 'ck-q' })`. Filters on registration and on the claim number, case, spaces, dashes and slashes ignored. A group with no hit is left out. The search box is never redrawn | `ckSearch` "Search registration or claim number" |
| 6. On us, due | Group, head `ckSecUs` "On us, due ({n})". Not drawn when empty | UX A3.1 |
| 7. Chase due | Group, head `ckSecChase` "No answer, chase due ({n})" | UX A3.2 |
| 8. No next step | Group, head `ckSecNone` "No next step ({n})" | UX A3.3 |
| 9. Waiting on them | Group, head `ckSecWait` "Waiting on them ({n})" | UX A3.4 |
| 10. Closed | Group, head `csClosed`, newest first, badge how it closed (`ckClosedNoResult` "No result" joins `pcClosedSettled` and the rest). 20, then `shMore` | |
| 11. The record | Group, head `ckRecordH` "What the history says". Rows: `ckRecIns` "How each insurer treats us" (only `claimMoney`, opens `claimInsurers`), `ckRecBus` "Buses by number of claims" (opens `claimBuses`). Each with chevron. Not drawn when there is no claim at all | |

**An open row** (parts 6 to 9). Title `ckRowT` "{reg} · {insurer}" (`ckNoBus` for no bus; insurer not known:
`ckNoInsurer`). Sub, wrapped (`sh-wrap` on the group): the next step in words, `InsureWords.step` and `who` through
`ckRowNext` "{step} ({who})", or `ckRowNoNext` "No next step"; then ` · ` and `ckRowNo` "claim {claimNo}" or `ckRowNoNo`
"no claim number"; then ` · ` and `ckRowAge` "{n} days old" (or `ckRowAgeUnknown` "age not known" when the accident date
is not known); then, with `claimMoney`, `csAmounts` as today. Right: `InsureWords.badge` as a `Kit.badge`: "3 days late"
red, "Due today" amber, "Chase now" amber, "Chase 22 Dec" grey, "No next step" amber. Chevron. `data-act="clOpen"`,
args the `claimId`, control `cl-row`, opens `claim`.

Example rows (made up):

| Title | Sub | Badge |
|---|---|---|
| XX90 OK 0080 · National Insurance | Hand over the papers asked for (us) · no claim number · 240 days old | 3 days late |
| XX90 OK 0114 · Oriental | Get the surveyor's report or the insurer's decision (insurer) · claim {claimNo} · 61 days old | Chase now |
| Bus not stated · National Insurance | No next step · no claim number · age not known | No next step |

More than 200 rows in a group: 200, then one `shMore` row that draws the rest (the most is 277).

**Office PC, 1024 to 1279 px.** The sheet over the phone column, 600 px. Same parts. Rows wrap as at 360 px.

**Desk, list pane 400 px.** Parts 1 to 11 in the pane, no header (the sidebar names it). Desk rows are 62 px with one
line of sub (`next/desk.css`), so the sub there is **only the next step** (`ckRowNext` or `ckRowNoNext`); the claim open
beside it has the rest. Counts strip cells are 133 px. A press opens the claim in the detail pane and marks the row. Up,
Down, Enter are the desk's own list keys. "/" focuses the search.

**States.** Loading: counts strip with "-" in each cell, then `Kit.skeleton(6)`; never a 0. Could not read:
`csReadFail`. No claim at all, after a pull: `Kit.empty({ icon: 'doc', title: csEmpty, sub: ckEmptySub })` and, for
`importClaims`, a button `ckImportRow` under it that opens `claimImport`. Nothing matched: `ckNoMatch` "Nothing matched
{q}". Everything waiting and nothing due: groups 6 to 8 are absent; nothing congratulates.

**Keys.** Tab order: counts (not focusable: spans), mails row, walk button, search, rows, record rows.

**Redraw.** Parts 1 to 4 and 6 to 11 each compared and replaced on their own; the search box never. **While the walk is
open, the list beneath is not drawn at all**; it notes it is behind and draws once when the walk closes (N-UI 2.3).

**Count.** `claimDesk.count(ctx)` is `NextClaims.number(ctx)` (2.2), or 0 when `null`, which draws no badge.

### 4.2 Inbox and Today, changed

Kinds in `next/screens/inbox.js`. Which items there are is `ClaimRules.attentionItems`' answer; the Inbox words, bands
and ranks them. **One row per claim, never one per paper.** A claim gives at most one of the first four kinds, in this
precedence: `claimDue`, `claimChase`, `claimMail`, `claimNoNext`.

| Kind | When | Band, tone | Basis | Title | Sub | A press opens |
|---|---|---|---|---|---|---|
| `claimDue` | A next step on us reaches its date | 3, `warn`; 7 or more days late: `crit` | days late | `ckAttDue` "{reg}: {step}, due today" or `ckAttLate` "{reg}: {step}, {n} days late" | `ckAttSub` "{insurer} · claim {claimNo}" or `ckAttSubNoNo` "{insurer} · no claim number" | `claim`, focus on the next-step card |
| `claimChase` | A step on them reaches its chase date | 3, `warn` | days waited | `ckAttChase` "{reg}: {who} has not answered for {n} days" | `ckAttChaseWhy` "Waiting for: {step}. Since {date}." | `claimChase` (UX E2); until S6 lands, `claim` |
| `claimMail` (S7) | A matched mail came in | 3, `warn` | hours since it came | `ckAttMail` "{reg}: new mail from {who}" | `ckAttMailWhy` "Read it and set the next step." | `claim`, the mail open |
| `claimNoNext` | An open claim with no next step that is **not** a past claim | 3, `warn` | days since last written | `ckAttNone` "{reg}: no next step" | `attClaimQuietWhy` (as today: "{stage}. Last written {date} by {name}.") | `claimNext`, the proposal filled in |
| `claimPastNone`, counted | Any open past claim has no next step | 3, `warn` | days open of the oldest | `ckAttPast` "{n} past claims have no next step" | `ckAttPastWhy` "Give each one a next step. About a minute each." | `claimWalk` |
| `claim`, `notClaim` | As built | As built | | | | As built |

- **`quietClaim` is no longer raised** once S1 lands: a claim with no next step is `claimNoNext` at once, and a claim with
  a next step always has a date (a next step cannot be saved without one, 4.4). The "14 days quiet" rule therefore has no
  claim left to fire on. Raised in 10.1.
- Cap of every new kind: `claimWork`. Stores: `claims`, `claimnotes`, `incidents`, `buses`, `meta`, `users`.
- A kind whose rows are not read yet is left out, and the Inbox's "still loading" line shows (as today).
- Writing the step, moving its date, or Done takes the row away until the next date (the next sync of the Inbox).
- Today's three top rows use the same `NextInbox.openItem(ctx, item, el)`.
- **v2.** `test_next_owner.js` compares Next's Inbox with v2's Attention. v2's `attention.js` gains the same five kinds
  through `ClaimRules.attentionItems`, worded in `v2/ui/claims.js`, so the parity holds. That is a change to an existing v2
  screen, not a new one.

### 4.3 The claim (`claim`), changed

Args `{ incidentId }` or `{ claimId }` (2.5). Title `clTitle`. Sub `csRowT` "{reg} · accident {date}", or `ckSubPast`
"{reg} · accident {date} · past claim", with `ckNoBus` and `ckNoDate` where not known. `detent: 'large'`, pane at the desk.

Body A (not told yet, the draft) and C (not claimed) are **unchanged**. Body B (told) is rebuilt in this order, which is
the order he works in (UX D). A past claim gets body B, with the differences in 4.3.6.

| # | Part | Drawn when |
|---|---|---|
| 1 | Hero, as today: label `pcStateSent`, `pcStateTold` or `ckPast` "Past claim"; value the stage; sub its date | Always |
| 2 | Offers: claim number in a mail (G4), new mail after closing | S7, when there is one |
| 3 | **The next step** (4.3.1) | Open claims |
| 4 | **The steps so far** (4.3.2) | Always |
| 5 | **The papers** (4.3.3) | Always (from S2) |
| 6 | **Mails** (4.3.4) | When there is at least one |
| 7 | Follow-ups, as today | As today |
| 8 | What went with the first notice: today's facts card and "The mail that went", now folded into one `details.cl-more` row `ckFirstMail` "The first notice: sent {date}" | Sent claims |
| 9 | Close, as today, plus `ckCloseNoResult` only on a past claim (4.3.6) | As today |

#### 4.3.1 The next step

One card, `div.fl-icard.ck-next`, region `data-cl-r="next"`.

| Case | `.fl-iname` | `.fl-iwhat` | Buttons (`.fl-ibtns`, each `button.fl-ib`) |
|---|---|---|---|
| A next step on us | the step's sentence | `InsureWords.nextLine`: "On us · due 20 Dec"; today: `span.ck-today` "On us · due today"; late: `span.ck-late` "On us · 3 days late (due 17 Dec)" | `ckDone` "Done" (`.ck-go`), `ckChange` "Change" |
| On them, not yet due | the step's sentence | "Surveyor · chase on 22 Dec" | `ckDone`, `ckChange` |
| On them, chase come | the step's sentence | `span.ck-today` `ckNoAnswer` "Surveyor · no answer for 9 days" | `ckChaseBtn` "Ask for the status" (`.ck-go`), `ckChange`; and under the card one row `ckDoneThey` "They answered: mark done" |
| No next step | `ckNoneT` "No next step" | `ckNoneWhy` "Nobody owns this claim until it has one." | one button, `.ck-one`: `ckSet` "Set the next step" (`.ck-go`). Card gets `.ck-next-none` |
| A proposal, after Done | `span.ck-prop` `ckProposed` "Proposed next", then the step's sentence | its `nextLine` | `ckUse` "Use this" (`.ck-go`), `ckChange` |
| Closed claim | Not drawn | | |

Under the card, when there are earlier next steps: `details.cl-more`, summary row `ckEarlier` "Earlier next steps ({n})",
inside one plain row each, newest first: title the step, sub `ckEarlierSub` "{who} · set by {name} {date} · {how} {date2}"
where how is `ckHowDone` "done" or `ckHowChanged` "changed". 10, then `shMore`.

**Done.** Some steps have a fact to write. Done on those opens that step's sheet through `App.swap`; saving it marks the
next step done in the same write, and the claim comes back showing the proposal. The others are marked done at once.

| Next step | Done opens |
|---|---|
| `claimNo` | `claimStep` `claimNo` |
| `survey` | `claimStep` `survey` |
| `handOver` | nothing if every asked paper is handed over; else the papers part gets the focus and a toast `ckHandFirst` "Mark the papers handed over first." |
| `bills` | `claimStep` `estimate` (only with `claimMoney`; without it, marked done at once) |
| `bank` | `claimStep` `paid` (the same rule) |
| `settle` | nothing: the Close group's Settled row does it (the same rule as today: off until paid) |
| any other | nothing: `ClaimRules.doneNext(claimId)` at once, toast `ckDoneToast` "Done. Proposed: {step}" |

After Done the card shows the proposal from `ClaimRules.propose(claim)`, which reads the chain (UX D4). **The proposal is
not saved.** "Use this" saves it (`ClaimRules.saveNext`), toast `ckNextSaved` "Next step saved". "Change" opens
`claimNext` with the proposal filled in. Leaving without either leaves the claim with no next step, which is honest: it
then shows "No next step" everywhere.

Works offline, as claim steps do. Done and Use this are `aria-disabled` with `shSaving` while they write; a second press
does nothing.

#### 4.3.2 The steps so far

Group head `pcSince`. Rows as today (`pcClaimNo`, `pcStepSurvey`, `pcStepEstimate`, `pcStepApproved`, `pcStepPaid`), each
icon `check-circle` green when filled, `clock` grey when not, sub its facts or `pcNotYet`, chevron, opens `claimStep`.
Added, in this place:

- **After `pcStepSurvey`: `ckStepAsked` "Papers asked".** Sub the latest letter: `ckAskedLine` "{who}, letter of
  {date}: {n} papers", then ` · ` `ckAskedMore` "{n} letters" when more than one. Not filled: `pcNotYet`. Opens
  `claimAsked`.
- **After `pcStepPaid`, only when filled:** `ckStepInvest` "Investigation" (sub `ckInvestLine` "From {date}: {note}") and
  `ckStepDispute` "Dispute" (sub `ckDisputeLine` "{which}, from {date}: {note}"). Each opens `claimEscalate` on its side.
- **Last row, when either is not filled:** `ckStepEscalate` "Investigation or dispute", sub `ckEscalateSub` "Only if it
  came to that", icon `warning` grey, chevron, opens `claimEscalate`.

Without `claimMoney`, the estimate, approved and paid rows say `ckStepDoneOn` "Done {date}" in place of their amounts, and
open nothing (their sheets hold amounts). The `pcShort` warning and the repair-cost foot are not drawn.

#### 4.3.3 The papers

Region `data-cl-r="papers"`. Data: `ClaimRules.papersOf(claim, rows)`, already in order: asked for, in the app, in the
office, handed over, not needed.

| Part | Drawn with |
|---|---|
| Missing line | `p.ck-miss` `ckMissing` "Missing for this claim: {n}" (n = papers asked for and not handed over), above the group. Not drawn at 0 |
| Papers | Group, head `{ title: ckPapers "Papers", link: ckPaperAdd "Add" }` (link opens `claimPaper` with `{ claimId, code: null }`). One row per paper: icon `doc` in the state's tile tone (`k-t-amber` asked, `k-t-blue` in the app, `k-t-green` handed over, `k-t-grey` the rest); title `InsureWords.paper`; sub `paperState().sub`, wrapped; badge `paperState().badge`; chevron; opens `claimPaper` with `{ claimId, code }`. A struck-off paper's row carries `.ck-struck` |
| Actions | Group, two rows, each chevron: `ckSendRow` "Send papers to the insurer or surveyor" (opens `claimSendPapers`; S5) and `ckPrintRow` "Print a checklist for a courier or hand delivery" (opens `claimPrint`; S5). Before S5 they are not drawn |
| Drive folder | Past claim only (OMD 7): a row `a.k-row` with `href` the folder, `target="_blank" rel="noopener"`, icon `doc`, title `ckDrive` "Open its Drive folder", sub `ckDriveWhy` "Google decides who can open it." No folder recorded: no row |
| KYC note | `p.sh-fact` `ckKycNote` "Aadhaar, PAN and cheque copies stay in the office. The app keeps their state, never the copy." Under the group, once, whenever any of the three is in the list |

Example (made up): "Missing for this claim: 3", then rows: Fitness certificate, "Asked by the surveyor, letter of 3
Dec", Asked for; Driving licence, "Asked for. In the app, ready to send", Asked for; PAN copy, "Asked by the surveyor,
letter of 3 Dec", Asked for; Policy copy, "From the policy", In the app; RC, "We hold it on paper", In the office.

**Desk.** The same rows in the 660 to 746 px pane. **Phone.** Rows wrap to two lines of sub at 316 px.

#### 4.3.4 Mails

Group head `ckMails` "Mails". Rows newest first, 10 then `shMore`. Each is a `details.cl-more`: the summary is a row
(icon `doc` grey for one we sent, `chat` blue for one that came in; title `ckMailTo` "To {name}: {what}" or `ckMailFrom`
"From {name}"; sub `ckMailSub` "{date} {time} · {subject}"); inside, `pre.cl-mail` with the text as stored. Under the text,
for a mail that came in with attachments: `p.sh-fact` `ckMailAtt` "{n} attachments, in the company mailbox" and, when the
server gives a link to the message, a link `ckMailOpen` "Open it in the mailbox" (`target="_blank" rel="noopener"`). An
attachment is never fetched, shown or listed by name.

`{what}` is `ckWhatNotice` "first notice", `ckWhatPapers` "papers", `ckWhatChase` "status request". Before S5 the group
holds only the first notice, so it is not drawn (the first notice stays in part 8).

#### 4.3.5 Offers (S7)

- **Claim number in a mail.** `fl-icard`: `.fl-iname` `ckNoOffer` "Claim number in the mail of {date}: {number}. Use
  it?"; buttons `ckNoUse` "Use it" (`.ck-go`; writes `claimNo` through `ClaimRules.saveClaimNo`, toast `pcClaimNoSaved`)
  and `ckNoNot` "Not this" (drops the offer for this mail). Only when the claim has no number. Needs nothing online.
- **New mail after closing.** `fl-icard`: `ckAfterClose` "New mail after closing: {date}, from {name}." Buttons
  `pcReopen` (`ClaimRules.reopenClaim`, as today) and `ckLeaveClosed` "Leave it closed".

#### 4.3.6 A past claim

The same body B, with:
- Hero label `ckPast`; value the stage it stood at (`pastStatus`) or the close; sub `ckPastFrom` "Brought in from the
  index sheet on {date}".
- In place of part 8, a card `.n4-card.in-facts` with `gp-kv`: `ckPastClaimNo` (or `ckRowNoNo`), `pcInsurer`, `ckPastPages`
  "Pages in its print file", `ckPastPapers` "Papers in its folder", `ckPastNoPrint` "Could not be printed" (only when
  above 0). A fact not in the row has no line.
- The index sheet's "Next step" sentence is the first follow-up, its sub `ckFromIndex` "from the index sheet".
- A closed "no result" past claim: hero `ckClosedNoResult` "No result", and the Reopen row (`ClaimRules.mayReopen`). Once
  reopened it has no next step, so it joins the walk.
- No Send, no first-notice parts, no driver.

#### 4.3.7 States, keys, redraw

- **Gone:** `pcGone` as today. **Could not read:** `csReadFail`.
- **Offline:** the next step, Done, Use this, papers, steps all work. Send papers and Chase rows stay pressable; their
  sheets say why they cannot send.
- **Keys:** no field in body B; Enter is the focused button. On open: the title; when opened from a `claimDue` row, the
  card's first button.
- **Redraw on a sync:** body B has no field, so the whole body is drawn again, scroll kept, if the string changed. Open
  `details` (earlier next steps, a mail) stay open: their keys are noted before and reopened after. A proposal on screen
  is dropped if the stored next step changed underneath it (somebody else set one).

### 4.4 Next step (`claimNext`), new

Args `{ claimId, preset }`, `preset` the proposal `{ code, who, date }` or nothing. `modal: true`, `detent: 'medium'`
(the kit lifts it to large on focus), title `ckNextTitle` "Next step", sub `{reg} · claim {claimNo}`.

**360 px, top to bottom.** One `div.in-form`, one group:

| # | Field | Drawn with | Notes |
|---|---|---|---|
| 1 | `ckNextWhat` "What happens next" | `.k-field.sh-stack` with `select.in-sel#ck-step` | Options 2.6 in order, first `ckNextPick` "Choose" (value empty). Start: the preset, else the current next step, else empty |
| 2 | `ckNextOther` "Say what" | `Kit.field` stack, 120 | Only when `other` is chosen; focused then |
| 3 | `ckNextWho` "Waiting on" | `.k-field.sh-stack` with `select.in-sel#ck-who` | `ckWhoUs` "Us", `ckWhoInsurer` "The insurer", `ckWhoSurveyor` "The surveyor", `ckWhoInvest` "The investigator", `ckWhoLawyer` "The lawyer", `ckWhoGarage` "The garage". Start: preset, else the step's usual "on" (2.6), else us. Changing the step moves this only if he has not touched it |
| 4 | `ckNextDue` "Due" when on us; `ckNextChase` "Chase on" when on them | `Kit.field` stack, `type="date"`, `min` today | Start: preset, else `ClaimRules.defaultDate(code, who, today)` (the chain's gap) |

Below the group: `k-foot` `ckNextHint` "The Inbox raises this claim on that date." A date more than 60 days out:
`p.in-warn` `ckNextFar` "That is {n} days away. Check the date." (a warning; it never stops a save).

**Footer.** Primary `ckNextSave` "Save the next step", control `ck-next-save`. Hint: `ckNeedStep` "Choose what happens
next.", then `ckNeedOther` "Say what happens next.", then `ckNeedDate` "Choose the date."

**Why selects, not chips.** Sixteen steps and six people do not fit as chips at 316 px; the chips would scroll sideways
and hide most choices. A select is the browser's own, types-ahead by keyboard ("s" for surveyor), and costs nothing to draw.

**Office PC and desk.** The same sheet, 600 px, 556 px form. Tab order: step, (say what), waiting on, date, save. Enter in
the date box or "say what" saves.

**Saving.** `ClaimRules.saveNext(claimId, { code, other, who, date })`. Toast `ckNextSaved` (offline `shSavedPhone`),
`h.close()`, `ClaimRules.kick()`, the claim drawn again with focus on the card. Works offline.

**Leaving.** The kit asks only when something was typed or chosen (`kitDiscardTitle`).

### 4.5 Papers asked (`claimAsked`), new

Args `{ claimId }`. `modal: true`, `detent: 'large'`, title `ckAskedTitle` "Papers asked for", sub reg and claim number.

| # | Part | Drawn with |
|---|---|---|
| 1 | `ckAskedWho` "Who asked" | `.in-chips` with `Kit.chips` id `ckAskedBy`: `ckWhoInsurer`, `ckWhoSurveyor`. Nothing picked at start |
| 2 | `ckAskedDate` "Date of their letter" | `Kit.field` stack `type="date"`, `max` today. Empty at start |
| 3 | The insurer's usual papers | Group head `ckAskedUsual` "{insurer} usually asks for". A `label.k-row` per paper of the insurer's standard list (4.16): title the paper, sub where it stands now (`paperState().sub`), `input.cl-tick` at the right. Unticked at start; a paper already asked for and not handed over is ticked and its sub says so. With no standard list: the shipped default list, and the head says `ckAskedDefault` "Papers usually asked for" |
| 4 | Other papers | `details.cl-more`, summary row `ckAskedMoreP` "Other papers ({n})", inside the rest of the 2.7 codes as tick rows. Aadhaar, PAN and cheque rows have sub `ckKycRow` "Stays in the office. Tracked, never held." |
| 5 | Something else | `Kit.field` stack `ckAskedOther` "Another paper (optional)", 60 |
| 6 | Note | `textarea.me-text` `ckAskedNote` "What the letter says (optional)", 300, 3 rows |

**Footer.** Primary `ckAskedSave` "Save: {n} papers asked for" (n counts ticks plus "another"; 0 reads `ckAskedSave0`
"Save"), control `ck-asked-save`. Hint, in order: `ckNeedWho` "Choose who asked.", `ckNeedLetter` "Choose the date of their
letter.", `ckNeedPaper` "Tick at least one paper."

**Saving.** `ClaimRules.saveAsked(claimId, { by, date, codes, other, note })`: adds a papers-asked step, sets each paper
to "Asked for", and, when the claim's next step is not already `handOver`, proposes it (the claim comes back with the
proposal card, 4.3.1). Toast `ckAskedSaved` "Saved: {n} papers asked for". Works offline.

**Office PC, desk.** 600 px. Tab: who chips, date, each tick box, other papers, another, note, save. Enter in the date or
"another" saves.

**Earlier letters.** Opened on a claim that already has letters, a group `ckAskedEarlier` "Earlier letters" sits last,
read only: one row per letter, title `ckAskedLine`, sub the paper names joined with commas, wrapped.

### 4.6 One paper (`claimPaper`), new

Args `{ claimId, code }`; `code: null` adds a paper (first a `Kit.picker` of the 2.7 codes not yet in the list, titled
`ckPaperPick` "Which paper"; closing the picker closes nothing else). `modal: true`, `detent: 'medium'`, title the paper's
name, sub reg.

| # | Part | Drawn with |
|---|---|---|
| 1 | Where it comes from | `p.sh-fact` `ckFrom` with the source, or `ckNoSource` "The app does not hold this paper." For KYC: `ckKycRow` |
| 2 | State | Section head `ckPaperState` "Where it stands"; `.in-chips` with `Kit.chips` id `ckPState`: `ckPOffice`, `ckPAsked`, `ckPGiven`, `ckPNone`. "In the app" is never a chip: the system sets it (2.7) |
| 3 | When asked for | `Kit.field` stack `ckAskedDate` date, and chips `ckAskedBy` as in 4.5. Prefilled from the latest letter |
| 4 | When handed over | `Kit.field` stack `ckGivenDate` "Date handed over", `max` today, start today; section head `ckGivenHow` "How"; `.in-chips` id `ckPHow`: `ckHowHand` "By hand", `ckHowCourier` "By courier", `ckHowOwnMail` "By mail, not from the app". "By mail from the app" is never a chip: Send papers writes it |
| 5 | When not needed | `Kit.field` stack `ckNoneWhy` "Why not needed", 120 |
| 6 | History | Group `ckPaperHist` "Changes", rows newest first: `ckPaperHistRow` "{state} · {name}, {date}". 5, then `shMore`. Not drawn for a new paper |

Parts 3 to 5 show only for their state. **Footer.** Primary `ckPaperSave` "Save", control `ck-paper-save`. Hint:
`ckNeedState` "Choose where it stands.", then `ckNeedLetter`, `ckNeedWho`, `ckNeedHow` "Choose how it was handed over.",
`ckNeedWhy` "Say why it is not needed."

**No field holds a paper's contents.** No number, no file box, no photo, for any paper, in this sheet.

**Saving.** `ClaimRules.savePaper(claimId, code, { state, date, by, how, why })`. Toast `ckPaperSaved` "Saved: {paper}".
Close, the claim drawn again, focus on that paper's row. Works offline. Two people: the later state wins; both are in the
history.

### 4.7 Investigation or dispute (`claimEscalate`), new

Args `{ claimId, side }`, side `invest` or `dispute`. `modal: true`, `detent: 'medium'`, title `ckStepEscalate`.

- `Kit.segmented` id `ckEscSide`: `ckStepInvest`, `ckStepDispute`. Start `side`, else `invest`. What was typed on one side
  is kept when switching (as `paid` does today).
- Investigation: `Kit.field` stack `ckEscDate` "From" date, `max` today; `textarea.me-text` `ckEscNote` "Note", 300.
- Dispute: section head `ckEscWhich` "Which"; `.in-chips` id `ckEscKind`: `ckEscGrievance` "Grievance", `ckEscOmbudsman`
  "Ombudsman", `ckEscLawyer` "Lawyer"; the same date and note.
- Footer primary `ckEscSave` "Save", control `ck-esc-save`. Hint `ckNeedDate`, then (dispute) `ckNeedWhich` "Choose which."
- Saving: `ClaimRules.saveStep(claimId, 'invest' | 'dispute', vals)`, toast `pcStepSaved`. Works offline. The stage still
  comes only from what is written (T-UX 3E2).

### 4.8 Send papers (`claimSendPapers`), new (S5)

Args `{ claimId }`. `modal: true`, `detent: 'large'`, title `ckSendTitle` "Send papers", sub reg and claim number. Prepare:
`claimWork`. Send: `sendClaim`. The first notice's rules hold (C-UX 3B): one mail, sent by the server, one button naming
where it goes, no confirm, never queued.

**360 px, top to bottom**

| # | Region (`data-ck-r`) | Drawn with |
|---|---|---|
| 1 | `to` | Section head `ckSendTo` "To"; `.in-chips` id `ckSendWho`: `ckWhoInsurer`, `ckWhoSurveyor`. Start: who asked in the latest letter, else the insurer. Under it a row: the name and address (insurer: its claim address, `pcNotSet` when none, with head link `pcChange` for `garageSetup`; surveyor: the address kept for that surveyor). Surveyor with no address: `Kit.field` stack `ckSurvMail` "Surveyor's email", `type="email"`, `inputmode="email"`, and foot `ckSurvKept` "Kept for {name}'s next claims." Copy line `pcCopyTo` and foot `pcCopyCompany`, as the first notice |
| 2 | `answers` | `.k-field.sh-stack` with `select.in-sel` `ckSendAnswers` "In answer to": `ckLetterOf` "Their letter of {date}" per papers-asked step, newest first, then `ckNoLetter` "No letter" |
| 3 | `att` | Group head `ckSendAtt` "Attached". A `label.k-row` per paper in the app: `.cl-att-i` picture or `doc` icon, title the paper, sub its size `ckSize` "{mb} MB" or `pcAttSending` or `pcAttTooBig`, `input.cl-tick`. Ticked at start: papers asked for (in the answered letter) and held. A driving licence is never ticked at start (C-UX owner answer 7): sub `pcAttLicWhy`. Nothing held: `k-foot` `ckSendNothing` "None of the papers is in the app." |
| 4 | `hand` | Group head `ckSendHand` "Following by hand or courier". Read-only rows, one per paper asked for and not ticked above, title the paper, sub `ckHandSub` "Named in the mail as following". KYC papers are always here, never in part 3. Empty: not drawn |
| 5 | `mail` | Group head `pcMail`: row `pcSubject` with `ckSubjPapers` "Claim {claimNo}, {reg}: papers, our ref {ref}"; `details.cl-more` `pcSeeMail`, `pre.cl-mail` the text from the server's preview. Waiting `pcMailWait`, offline `pcMailOffline` |
| Footer | | Result of the last Send as `p.in-warn` (`in-warn-bad` for a failure). Primary, control `ck-send-papers`, two lines in `.cl-send`: `ckSendBtn` "Send to {name}", then the address in `.cl-send-b`. Hint: the first of `ClaimRules.sendWhyNot`: `pcWhyPerm`, `pcWhyOffline`, `clWhyNoMail`, `ckWhyNoAddr` "{name} has no email address.", `ckWhyNothing` "Tick a paper, or there is nothing to send.", `pcStopUploading`, `pcWhyChecking`, `pcWhyNoPreview` with `pcAskAgain` |

**The mail text** (server-built; this is what the preview shows, English, plain text):

```
Dear Sir or Madam,

Claim number: {claimNo}   Our reference: {ref}
Vehicle: {reg}   Date of accident: {date}
In answer to your letter of {letterDate}.

Attached:
- {paper}
- {paper}

Following by hand or courier:
- {paper}

{company}
{sender name}, {company phone}
```

No ID number is in the text: a KYC paper is named by its kind ("PAN copy"), never by what is on it.

**Send.** As the first notice (N-UI 4.8 "Send"): keep, then `Sync.claimPapersSend(claimId, draft, digest)`; meanwhile every
control is `aria-disabled` and the button says `ckSendingTo` "Sending to {name}...". The device never writes "handed over
by mail" itself: the server's record brings it. Answers:

| Answer | What he sees |
|---|---|
| Sent | Toast `ckSentPapers` "Sent to {name}: {n} papers". The sheet closes; the claim shows the papers "Handed over, by mail from the app" once the record arrives (until then `shNotSent` grey on those rows) |
| Some too large | Before the press, on the rows: `pcAttTooBig`. After: `pcTooBig`; the rest went; those stay "In the app" |
| Something changed since the preview | `pcChanged`, the new mail open |
| No answer | `pcNoAnswer`. Send again is safe: the server answers "already sent" if it went |
| Two people press at once | One mail goes. The other sees `ckAlreadyPapers` "Sent by {name} at {time}." |
| Any refusal | Its sentence (N-UI 8.4's table, the same codes) |

**Enter does not send** (2.1). Focus on open: the title; after Send, the result line (`tabindex="-1"`).

**Office PC, desk.** 600 px over the page. Tab: to chips, (surveyor address), in answer to, each tick, see the mail, Send.

**Redraw on a sync.** `att` (unless it holds the focus), `hand`, `mail`, the footer. Never `to` while its field has the
focus, never `answers` while its select is open.

### 4.9 Chase (`claimChase`), new (S6)

Args `{ claimId }`. `modal: true`, `detent: 'medium'`, title `ckChaseTitle` "Ask for the status", sub reg and claim number.

- **Facts.** `.n4-card.in-facts` with `gp-kv`: `ckChaseFor` "Waiting for" (the step), `ckChaseSince` "Since" (date and
  `ckDaysN` "{n} days"), `ckChaseLast` "Last asked" (date, or `ckChaseNever` "Not asked yet").
- **To.** As 4.8 part 1, start: the step's "on" when it is the insurer or the surveyor; investigator, lawyer or garage:
  `ckChaseNoMail` "The app mails only the insurer or the surveyor. Write down a call with Change." and no Send.
- **The mail.** `pcSubject` `ckSubjChase` "Claim {claimNo}, {reg}: status, our ref {ref}"; `details.cl-more` with the text.
  No attachments, ever.
- **Footer.** Primary, control `ck-chase-send`, `.cl-send` two lines `ckSendBtn` and the address. Hint as 4.8 without
  `ckWhyNothing`.
- **After it went.** Toast `ckChased` "Asked {name}. Next chase {date}." The chase is written on the claim and the chase
  date moves on by the same gap (`ClaimRules`). Close.
- **Offline.** Send off with `pcWhyOffline`. Enter does not send. At OMD 5 = yes, this sheet stays for a chase by hand.

**The mail text:**

```
Dear Sir or Madam,

Claim number: {claimNo}   Our reference: {ref}
Vehicle: {reg}   Date of accident: {date}

We are waiting for {what} since {sinceDate}. Please tell us where the claim stands.

{company}
{sender name}, {company phone}
```

### 4.10 Print checklist (`claimPrint`), new (S5)

Args `{ claimId }`. `modal: true`, `detent: 'large'`, title `ckPrintTitle` "Checklist for the courier", sub reg.

- **On screen.** A `label.k-row` per paper that is not "Not needed": title the paper, sub its state's words, `input.cl-tick`
  "Enclosed". Ticked at start: papers asked for and not handed over. Below: `k-foot` `ckPrintWhy` "Prints one page in
  English. Amounts are never printed."
- **Footer.** Two buttons side by side (`k-n2`): `ckPrintBtn` "Print" (primary, icon `print`, control `ck-print`) and
  `ckMarkGiven` "Mark the ticked ones handed over" (secondary). The second opens nothing new: it shows chips `ckHowHand`,
  `ckHowCourier` and a date (today) in place of the list, and its own Save (`ClaimRules.savePapers`, toast `ckMarkedGiven`
  "Marked: {n} papers handed over"). Works offline.
- **Print.** As the gate pass (`passes.js` `printSlip`): the page is drawn into a `div.ck-print` on the body, English
  labels whatever the app language, `window.print()`, removed on `afterprint` and after 60 s at most. Chrome 109 prints it.
  What is printed, top to bottom: `h1` "Claim papers checklist"; a `dl.gp-kv` with Our reference, Insurer, Claim number,
  Vehicle, Date of accident, In answer to the letter of; a `table` with columns "Paper", "Enclosed" (an empty
  `span.ck-box`, ticked ones drawn with an X), "Remarks" (empty); under it `div.ck-sign` with "Sent by: ____ Date: ____
  Docket number: ____ Received by: ____". No amount, no paper's contents, no ID number.
- **States.** A claim with no papers listed: `Kit.empty({ icon: 'doc', title: ckPrintNone "No papers listed yet." })`, no
  footer.

### 4.11 Insurer mails not matched (`claimMailsIn`), new (S7)

Opened from the Claims list's row (4.1 part 3). Only once the server reports mail-in set up; else the sheet is the lock
state with `ckMailsOff` "Reading insurer mail is not set up." Title `ckMailsInTitle` "Insurer mails not matched", sub
`ckMailsInN` "{n} mails". Pane at the desk.

- One group, newest first, 50 then `shMore`. A row each: icon `chat` grey; title `ckMailFrom`; sub `ckMailSub`; a third
  line `.ck-facts` with the first 140 characters of the text. Press: a `details` opens in place (not a new sheet) with the
  text, `ckMailAtt` if any, and two buttons (`fl-ibtns`): `ckMailPick` "This claim..." (a `Kit.picker` of open and
  closed claims, title `ckMailPickT` "Which claim", items "{reg} · {insurer} · claim {claimNo}", searchable) and
  `ckMailNotClaim` "Not about a claim".
- After a pick: toast `ckMailMatched` "Put on {reg}'s claim." The row leaves. Needs a connection (the match is the
  server's write): offline both buttons `aria-disabled` with `shOffline`.
- Empty: `Kit.empty({ icon: 'check-circle', title: ckMailsNone "Every mail is matched." })`.
- Attachments: only the count line. Never a name, never a file.
- **Redraw on a sync:** the list, the open `details` kept open by its mail id.

### 4.12 Import past claims (`claimImport`), new (S3)

Owner only (`importClaims`). From Profile. `modal: true`, `detent: 'large'`, title `ckImpTitle` "Import past claims". One
state machine, as `importExcel`: choose, reading, check, writing, done. **Nothing is written before the press in "check".**
The file is read by `NextImport.loadFile` (no library; `.xlsx` through `DecompressionStream`, or `.csv`); binary `.xls` is
refused with `importExcel`'s own sentence.

| State | Body | Footer |
|---|---|---|
| Choose | `p.sh-fact` `ckImpWhat` "The index sheet of past claims, saved from Excel as .xlsx or .csv. Nothing is written until you press Bring in."; a `label.k-row.in-file` `ckImpChoose` "Choose the file", hidden file box `accept=".xlsx,.csv"` | none |
| Reading | `Kit.skeleton(4)` and `p.sh-fact` `ckImpReading` "Reading {name}" | none |
| Wrong file | Choose again, with `p.sh-err` `ckImpNoCol` "This file has no column called "{col}". Nothing was written." or `ckImpEmpty` "This file has no rows." | none |
| Check | Groups below | Segmented and the button |
| Writing | `p.sh-fact` `ckImpWriting` "Writing {n} of {m}" (`aria-live="polite"`) and `div.ck-bar` with `i` at `scaleX(n/m)` | none; while writing the sheet's `confirmClose` words are these, so Escape and the close button ask `ckImpStopAsk` "Stop? The claims written so far stay, and running it again finishes the rest." |
| Done | `Kit.empty({ icon: 'check-circle', title: ckImpDone "{n} claims brought in", sub: ckImpDoneSub "{m} passed over: already in the app." })` | `ckImpWalk` "Give them a next step" (primary; `App.swap(h, 'claimWalk', {}, { back: false })`), only when any open one has none; `ckImpClose` "Close" (secondary) |

**Check, top to bottom.** Every count right-aligned in `span.ck-n`.

| Group head | Rows |
|---|---|
| `ckImpRows` "In the file: {n} rows" | `ckImpSettled` "Settled and paid", `ckImpClosed` "Closed", `ckImpRejected` "Rejected", `ckImpNoResult` "Old, no result", `ckImpOpen` "Open" |
| `ckImpBuses` "Buses" | `ckImpBusMatch` "Match a bus in the list", `ckImpBusOther` "Not in the bus list (kept as written)", `ckImpBusNone` "No bus written". The second opens a `details` with the first 20 registrations |
| `ckImpGaps` "Missing" | `ckImpNoDate` "No accident date", `ckImpNoNo` "No claim number", `ckImpOddStatus` "Status not understood" (not drawn at 0). Foot `ckImpGapsWhy` "These come in, marked as such." |
| `ckImpSame` "Already in the app: {n}" | Not drawn at 0. Foot `ckImpSameWhy` "Passed over, never merged." and a `details` listing them: "{reg} · {date} · claim {claimNo}", first 20 |

Then `Kit.segmented` id `ckImpWhich`: `ckImpOpenOnly` "The open ones ({n})" (start, OMD 1) and `ckImpAll` "All ({n})".
Then the primary `ckImpGo` "Bring in {n} claims", control `ck-import`, hint none. Offline: the primary is
`aria-disabled`, hint `shOffline` (a production write; the owner presses it with a connection).

**Writes.** `ClaimRules.importPast(rows, which)` in batches of 100, a `setTimeout` between (as `importExcel`). The bar moves
after each batch. Running it again writes nothing for a row already in.

**Column map.** The import reads the first row as headers and matches them by name (case, spaces and the "(Rs)" or
"(link)" tails compared loosely). `Bus`, `Claim number`, `Accident date`, `Insurer` and `Status` must be there; a missing
one is `ckImpNoCol` with its name, and nothing is written. The others may be absent.

| Column | Becomes |
|---|---|
| Bus | The claim's bus: matched to a bus in the list by `Insure.canonReg`; no match, kept as the registration text. "Not stated", "Not stated in the mail" or empty: no bus (`ckNoBus`), counted in `ckImpBusNone` |
| Claim number | `claimNo`. Empty: none (`ckRowNoNo`), counted in `ckImpNoNo` |
| Accident date | The accident date, read from the form "13 Dec 2026". Empty or not readable: no date (`ckNoDate`), counted in `ckImpNoDate`; the claim's age is then unknown |
| Insurer | Matched to an insurer in the list by name, case and spaces ignored. No match: the name is kept as text on the claim; no insurer is added to the list |
| Status | The claim's state and step, by the table below |
| Claimed (Rs) | The estimate amount, Indian grouping read ("1,60,269" is 160269); no date on that step. Empty or not readable: none |
| Paid (Rs) | The paid amount, read the same way, "paid to us" |
| Paid on | The paid step's date, read like the accident date |
| Next step | The claim's first follow-up note, its sub `ckFromIndex` |
| Print file (link) | Kept as a Drive link on the claim (OMD 7 default) |
| All papers (folder link) | Kept as the claim's Drive folder link: the `ckDrive` row (4.3.3) and the walk's link (4.13). When it is empty and the print-file link is not, that link is shown in its place |
| Pages, Papers, Could not be printed | Kept as facts on the claim (UX I1.4): 4.3.6's `ckPastPages`, `ckPastPapers` and `ckPastNoPrint` (the last only when above 0). Empty or not a whole number: no line |

**Status mapping.** Matched on the words before the colon; what follows the colon is the sub-state or the reason.

| Status written | Becomes |
|---|---|
| Settled and paid | Closed, settled; the paid step from Paid (Rs) and Paid on |
| Closed | Closed with the close reason `closed` (UX K1 counts it apart from settled and rejected); badge `ckImpClosed` "Closed" |
| Rejected by the insurer | Closed, rejected, no reason |
| Rejected: {reason} | Closed, rejected, the reason as written |
| Open: papers asked for by the insurer or surveyor | Open past claim, stood at `ckStPapers`. No papers-asked step is written (no letter date, no papers named) |
| Open: survey stage | Open, stood at `ckStSurvey` |
| Open: accident reported, survey to start | Open, stood at `ckStReported` |
| Open: under investigation | Open, stood at `ckStInvest` |
| Open: grievance filed | Open, stood at `ckStDispute` |
| Open: approved, payment awaited | Open, stood at `ckStApproved` |
| Old, no result found: {sub-state} | Closed, "no result" (OMD 9), reopenable; the sub-state kept as where it stood, by the same words as the open ones |
| Anything else | Comes in open with no stood-at status, and is counted in the check's Missing group as `ckImpOddStatus` "Status not understood" |

Every open past claim comes in with no next step, so it is in the walk. Its proposal (4.13) comes from where it stood.

**Office PC, desk.** 600 px. Tab: file row, the segmented control, Bring in.

### 4.13 Bring in the open claims (`claimWalk`), new (S3)

Built like Fill in policies (N-UI 4.2), and drawn with its classes. `modal: true`, `detent: 'large'`, title `ckWalkTitle`
"Give each claim a next step", sub `ckWalkN2` "Claim {n} of {m}" (`aria-live="polite"`). The list:
`ClaimRules.walkList(read, now)`, open past claims with no next step, in its order.

**360 px, top to bottom.** One `div.in-walk`.

| Part | Drawn with |
|---|---|
| 1. Status line | `p.in-last`, `aria-live="polite"`, height kept when empty. One of `ckWalkSaved` "Saved {reg}.", `ckWalkSkipped` "Skipped {reg}.", `ckWalkPassed` "Passed over {reg}: {name} set its next step at {time}." |
| 2. The claim | `.n4-card.in-bus`, **last in the markup**, drawn above the form by `.in-walk`: `.in-bus-r` the registration or `ckNoBus`; `.in-bus-l` lines: `ckWalkIns` "{insurer} · claim {claimNo}" (or `ckRowNoNo`); `ckWalkAge` "Accident {date}, {n} days ago" or `ckWalkNoDate` "Accident date not known"; `ckWalkStood` "Stood at: {status}"; then `div.ck-old` with `span.ck-old-l` `ckOldL` "Next step, from the index sheet" and the sentence; then `a.in-drive` `ckDrive` (`target="_blank" rel="noopener"`) or `ckNoDrive` "No Drive folder recorded." The Drive link is the last Tab stop, so Enter there cannot lose his place |
| 3. The form | 4.4's three fields, ids prefixed `ck-w-`. Start: `ClaimRules.propose(claim)` (from its stood-at status) |
| 4. Papers | Only when the step is `handOver`: 4.5 part 3's tick rows (the insurer's usual papers), head `ckWalkPapers` "Which papers were asked for (optional)" |
| 5. Stop | Group, one row, icon `close`, title `ckWalkStop` "Stop for now". The same as Escape |
| Footer | `ckWalkSkip` "Skip" (secondary) and `ckWalkSave` "Save and next" (primary, control `ck-walk-save`), side by side (`k-n2`), then the one reason as hint (4.4's) |

**One claim to the next.** Save: `ClaimRules.saveNext` (and `saveAsked` when papers are ticked, with by `insurer` and no
letter date: `ckWalkNoLetter` is the papers' sub, "Asked for, letter date not recorded"). Nothing waits for the network.
The next claim is read from the device again first: if somebody set its next step meanwhile, it is passed over and the
status line says who. **Nothing is carried** from one claim to the next: each claim's proposal is its own. Skip once puts
it at the end, twice leaves it. The body is replaced in place (no entry animation), scroll to top, `h.clean()`, focus.

**Focus on each claim.** The step select. On a touch screen: the title once, when it opens; afterwards `blur`, so the
keyboard closes.

**Keys for a whole claim.** Step (arrow keys or a letter), Tab, waiting on, Tab, date, Enter. Tab order: step, (say
what), waiting on, date, papers, stop, skip, save, Drive link.

**Leaving.** `confirmClose` with `ckWalkLeaveAsk` "Leave {reg} without saving?", `poLeaveYes`, `poLeaveNo`. Asks only when
this claim's fields were touched.

**End.** `Kit.empty({ icon: 'check-circle', title: poWalkDone, sub: ckWalkTally "{saved} saved, {skipped} skipped." })`;
footer `ckWalkAgain` "Go through the {n} skipped again" (secondary, only when some were skipped) and `ckWalkBack` "Back to
the claims" (primary, focused). Nothing to do at all: `ckWalkNone` "Every open claim has a next step." with the same
button.

**Desk, office PC.** The same sheet over the page, 600 px. The list behind keeps its place and is not drawn (4.1).

**Redraw on a sync.** Only part 1 and the counter. **Measure** (section 11): Save and next on the fixture, on the slowest
office PC there is.

### 4.14 One bus's claims, one insurer's claims (`claimsOf`), new (S4)

Args one of `{ busId }`, `{ reg }` (a registration not in the bus list), `{ insurerId }`. Pane at the desk, `detent:
'large'` on a phone. Cap `logIncident`. Title the registration or the insurer's name; sub `ckOfN` "{n} claims".

- One group, newest accident first; undated last. Row: title `ckOfRow` "Accident {date} · {insurer}" (for `insurerId`:
  `ckOfRowIns` "{reg} · accident {date}"); sub the stage or close in `InsureWords.stage` words, then with `claimMoney` `ckOfMoney` " ·
  claimed ₹{a} · paid ₹{b}" (only the parts it has); chevron; opens `claim`. Past claims carry the same badge `ckPast`
  grey on the right.
- With `claimMoney`, a foot `ckOfTotal` "Paid ₹{paid} of ₹{claimed} claimed, over {n} claims with both figures."
- Empty: `Kit.empty({ icon: 'doc', title: ckOfNone "No claims." })`. Not reachable from the bus row (it is not drawn at 0).
- **Desk.** In the pane. **Phone, office PC.** A sheet. Redraw: whole body.

### 4.15 How each insurer treats us (`claimInsurers`), new (S4)

Cap `claimMoney`. Title `ckRecIns`, sub `ckRecSpan` "{n} claims, accidents {y1} to {y2}". Pane at the desk. Data:
`ClaimRules.insurerRecord(read)`, computed on the device (at most a few hundred claims; no budget concern, still measured
in section 11).

- Above the list, until all past claims are in (OMD 1): `p.in-warn` `ckHistPart` "Only {n} past claims are in the app.
  Bring in all of them to read the whole history." (owner: with a `k-link` `ckImportRow` that opens `claimImport`).
- One group, most claims first. A row each, `sh-wrap`: title the insurer's name; right `span.ck-n` the count; sub
  `ckInsResults` "Settled {a} · rejected {b} · closed {c} · no result {d} · open {e}" (a part with 0 stays, written "0":
  these are counts of read rows); then `span.ck-facts` lines:
  - `ckInsDays` "Paid in {d} days from the accident (middle value, over {n} claims)", or `ckInsDaysNone` "Days to pay: not
    known (no claim with both dates)".
  - `ckInsShare` "Paid {p}% of what was claimed (over {n} claims with both figures)", or `ckInsShareNone` "Paid share: not
    known (no claim with both figures)".
  - `ckInsOpen` "₹{amount} still open", only when above 0.
  - `ckInsLeftOut` "{n} claims with no date are left out of the days", only when above 0.
- Chevron; opens `claimsOf` with `{ insurerId }`.
- No chart, no year filter (UX 5).
- **Phone at 316 px:** three to five lines a row. **Desk pane:** the same lines, one row wide.

### 4.16 Buses by number of claims (`claimBuses`), new (S4)

Cap `logIncident`. Title `ckRecBus`, sub `ckRecSpan`. Pane at the desk. Data: `ClaimRules.busRecord(read)`, grouped by the
canonical registration (`Insure.canonReg`).

- One group, most claims first, then latest accident first. Row: title the registration; right `span.ck-n` the count; sub
  `ckBusLast` "Last accident {date}" (`ckBusLastNone` "No accident date"), then with `claimMoney` `ckBusPaid` " · ₹{amount}
  paid in total"; a registration not in the bus list adds `ckBusGone` " · not in the bus list". Chevron; opens
  `claimsOf` with `{ busId }` or `{ reg }`.
- Foot `ckBusNoneFoot` "{n} claims name no bus and are not counted here." when above 0.
- No driver names (UX 5). All rows drawn (110 at most); past 200, `shMore`.

### 4.17 Insurers (`insurer`), changed (S2 for papers, S7 for addresses)

Two groups added after the existing fields and before "Policies with this insurer":

- **`ckInsPapersH` "Papers it usually asks for".** A `label.k-row` per 2.7 code (`other` excluded), `input.cl-tick`
  ticked when in its standard list. A new insurer starts with the shipped default list ticked. Foot `ckInsPapersWhy`
  "Ticked papers start each new claim's paper list for this insurer."
- **`ckInsFromH` "Its mail comes from (optional)".** `Kit.field` stack `ckInsFrom` "Addresses, with commas between",
  `type="text"`, `inputmode="email"`, 300. Foot `ckInsFromWhy` "Used to match its mails to claims." Only once mail-in is set
  up (S7). Checked by `ClaimRules.insurerProblem` with a new code `badFrom` → `ckInsBadFrom` "This address does not look
  right: {mail}".

The `insurers` list sheet gains, only when the server reports a mail-in address (S7), a foot `ckInsForward` "Forward
insurer and surveyor mail to {address}." Never a password, never mailbox settings (UX 4).

Regional offices: `UNKNOWN: one National Insurance office or several (UX H)`. Not drawn. If several, the insurer sheet
gets a list of offices and the claim a select; that is a new UX question, not a builder's choice.

Offline: as today, Save off with `shOffline` (one shared record).

### 4.18 New job card (`newJob`), changed (S2)

After a bus is chosen, for who holds `logIncident` only, when `ClaimRules.surveyPending(busId)` is true (an open claim on
that bus with no survey written): a `p.fl-warn` (the class `newJob` already uses for "this bus has an open card")
`ckJobNote` "Claim open on this bus, survey not done. Photograph the damage before repair, or wait for the surveyor." and
under it a row `ckJobOpen` "Open the claim", chevron, opening `claim` through `App.swap`. It does not stop Save. A
mechanic or the store never sees it (they do not hold `logIncident`, and the rule is asked only for who does).

`UNKNOWN (UX C4): may repair start before the survey?` If starting early cuts the payment, the note becomes `fl-warn` with
`warning` icon and red text (`in-warn-bad`); the words stay.

### 4.19 The daily WhatsApp message (S6): no screen

The server's job and template, as the renewal reminder (OA 5). Nothing in the app. The template text, for the owner to
put to Meta (English; a Hindi template is a second approval):

```
Claims needing us today: {{1}}
{{2}}
Open Saathi, Money, Insurance claims.
```

`{{2}}` is one line per claim, "{reg}: {step}", at most 10, then "and {n} more". No amount, no claim number, no name.

### 4.20 v2

v2 grows no screen (UX 0.4). Two changes to existing v2 files keep it working on the shared rules: `v2/ui/claims.js`
gets words for the three new steps (papers asked, investigation, dispute) and the close reason "no result", or its stage
line shows a code; and `v2/screens/attention.js` gets the new kinds (4.2) for the parity test. A past claim opened in v2
shows as a told claim with no first notice; v2 offers no next step, papers or mails.

---

## 5. Who may, and the control each declares

`App.screen` / `App.defineSheet` third argument, `{ cap: { id, where } }`.

| Screen or sheet | cap: control id |
|---|---|
| `claimDesk` (screen) | `logIncident`: `ck-desk-row`; `claimWork`: `ck-desk-row` |
| `claims` | `logIncident`: `cl-row` (as today); `claimWork`: `ck-walk-start`; `claimMoney`: `ck-totals` (on the strip) |
| `claim` | as today, plus `claimWork`: `ck-next-done` (the card's Done) |
| `claimNext` | `claimWork`: `ck-next-save` |
| `claimAsked` | `claimWork`: `ck-asked-save` |
| `claimPaper` | `claimWork`: `ck-paper-save` |
| `claimEscalate` | `claimWork`: `ck-esc-save` |
| `claimSendPapers` | `sendClaim`: `ck-send-papers` |
| `claimChase` | `sendClaim`: `ck-chase-send` |
| `claimPrint` | `claimWork`: `ck-print` |
| `claimMailsIn` | `claimWork`: `ck-mail-pick` |
| `claimImport` | `importClaims`: `ck-import` |
| `claimWalk` | `claimWork`: `ck-walk-save` |
| `claimsOf` | `logIncident`: `ck-of-row` |
| `claimInsurers` | `claimMoney`: `ck-record` |
| `claimBuses` | `logIncident`: `ck-bus-row` |
| `newJob` | as today; the note declares nothing (it is read only) |
| `profile` | `importClaims`: `profile-claim-import` |

The ways in that `test_next_caps.js` follows: the desk item to `claimDesk`; `moneyMore` slot to `claims`; `busTop` slot
to `claimsOf`; Profile row to `claimImport`; `claim` to `claimNext`, `claimAsked`, `claimPaper`, `claimEscalate`,
`claimSendPapers`, `claimChase`, `claimPrint`, `claimStep` by `App.swap(h, '...')` with literal names; `claims` to
`claimWalk`, `claimMailsIn`, `claimInsurers`, `claimBuses`; the Inbox to `claimNext`, `claimChase`, `claimWalk` by literal
`ctx.open(...)`. **Nothing is added to ALLOWLIST.**

---

## 6. Motion

Nothing new moves except one bar. Every sheet, dialog, toast, shake and press is the kit's, transform and opacity only,
with the kit's tokens and its `prefers-reduced-motion` rule.

| What | Why | Property, time, easing |
|---|---|---|
| A sheet opens, closes | It came from there, it went back | the kit: `transform`, `--d-sheet` / `--d-exit`, `--e-sheet` / `--e-out` |
| Save pressed while it is off | It cannot, and here is why | `Kit.shake`, `--d-shake` |
| The import's bar fills | 277 rows take seconds on a slow PC; a bar that moves says it has not hung | `transform: scaleX`, `--d-base`, `--e-out`; none under reduced motion |
| The next claim in the walk | **No movement.** Up to 43 times in a row (277 if all are brought in open) | none |
| Done becomes a proposal; a paper's state changes; a region drawn again | **No movement.** Frequent, and on a Core 2 Duo a transition per row is felt | none |
| A `details` opens | **No movement.** The browser's own | none |

---

## 7. Hindi

Set in the same boxes; text 2 px taller in line (`:lang(hi)` rules in 1.4 and the kit's own). **Check on a real Hindi
phone at 360 px:** the four list group heads; the walk's two footer buttons (may stack: allowed); the import's
segmented control (two long labels: stack it if they wrap); the next-step card's two buttons. All Hindi in section 8 is a
draft for Bhuwan or the office to read before release. Aadhaar, PAN, RC, PUC, FIR, PDF, MB stay in Latin letters.

---
## 8. Words

Registered with `W.register`, each in the file named. `<id>One` is the form for one, used by `InsureWords.say` when n is 1.
An id carried from PR #25 keeps its text; it is listed in 8.9, not again here. Ids that are only `data-act` names of
chips and segmented controls (`ckAskedBy`, `ckPState`, `ckPHow`, `ckEscSide`, `ckEscKind`, `ckSendWho`, `ckImpWhich`) are
not words. Every Hindi line is a draft.

### 8.1 `next/insurewords.js`: steps, people, due lines, papers

| id | English | Hindi (draft) |
|---|---|---|
| `ckSTell` | Tell the insurer | बीमा कंपनी को बताइए |
| `ckSClaimNo` | Get the claim number | क्लेम नंबर लीजिए |
| `ckSSurvey` | Get the survey done | सर्वे कराइए |
| `ckSFinal` | Find the final surveyor | फ़ाइनल सर्वेयर का पता कीजिए |
| `ckSHandOver` | Hand over the papers asked for | माँगे गए कागज़ दीजिए |
| `ckSBills` | Send the repair bills, invoice and receipt | मरम्मत के बिल, इनवॉइस और रसीद भेजिए |
| `ckSReinspect` | Fix a reinspection date | दोबारा जाँच की तारीख़ तय कीजिए |
| `ckSReport` | Get the surveyor's report or the insurer's decision | सर्वेयर की रिपोर्ट या बीमा कंपनी का फ़ैसला लीजिए |
| `ckSOriginals` | Courier the originals | असली कागज़ कूरियर कीजिए |
| `ckSStatus` | Ask for the status | क्लेम की स्थिति पूछिए |
| `ckSDischarge` | Sign the discharge voucher | डिस्चार्ज वाउचर पर दस्तख़त कीजिए |
| `ckSBank` | Check the bank for the payment | बैंक में भुगतान देखिए |
| `ckSSettle` | Close as settled | निपटा मानकर बंद कीजिए |
| `ckSDispute` | Dispute: lawyer, grievance or Ombudsman | विवाद: वकील, शिकायत या लोकपाल |
| `ckSInvest` | Deal with the investigator | जाँचकर्ता से निपटिए |
| `ckSOther` | Something else... | कुछ और... |
| `ckWhoUs` | Us | हम |
| `ckWhoInsurer` | The insurer | बीमा कंपनी |
| `ckWhoSurveyor` | The surveyor | सर्वेयर |
| `ckWhoInvest` | The investigator | जाँचकर्ता |
| `ckWhoLawyer` | The lawyer | वकील |
| `ckWhoGarage` | The garage | गैराज |
| `ckDue` | On us · due {date} | हम पर · {date} तक |
| `ckDueToday` | On us · due today | हम पर · आज तक |
| `ckLate` | On us · {n} days late (due {date}) | हम पर · {n} दिन देर ({date} तक था) |
| `ckLateOne` | On us · 1 day late (due {date}) | हम पर · {n} दिन देर ({date} तक था) |
| `ckChaseOn` | {who} · chase on {date} | {who} · {date} को पूछना है |
| `ckNoAnswer` | {who} · no answer for {n} days | {who} · {n} दिन से जवाब नहीं |
| `ckBLate` | {n} days late | {n} दिन देर |
| `ckBLateOne` | 1 day late | {n} दिन देर |
| `ckBToday` | Due today | आज तक |
| `ckBChase` | Chase now | अभी पूछिए |
| `ckBOn` | Chase {date} | {date} को पूछना |
| `ckBNone` | No next step | अगला कदम नहीं |
| `ckStReported` | Reported, waiting for a survey | बताया, सर्वे का इंतज़ार |
| `ckStPapers` | Papers asked | कागज़ माँगे गए |
| `ckStSurvey` | Survey | सर्वे |
| `ckStInvest` | Under investigation | जाँच चल रही है |
| `ckStDispute` | Grievance or dispute | शिकायत या विवाद |
| `ckStApproved` | Approved, waiting for payment | मंज़ूर, भुगतान का इंतज़ार |
| `ckNoBus` | Bus not stated | बस दर्ज नहीं |
| `ckNoDate` | date not known | तारीख़ पता नहीं |
| `ckPolicy` | Policy copy | पॉलिसी की कॉपी |
| `ckFitness` | Fitness certificate | फ़िटनेस सर्टिफ़िकेट |
| `ckPermit` | Permit | परमिट |
| `ckRoadTax` | Road tax | रोड टैक्स |
| `ckPuc` | PUC | PUC |
| `ckRc` | RC | RC |
| `ckLicence` | Driving licence | ड्राइविंग लाइसेंस |
| `ckPhotos` | Damage photos | नुकसान की फोटो |
| `ckBills` | Repair invoice and bills | मरम्मत का इनवॉइस और बिल |
| `ckReceipt` | Payment receipt | भुगतान की रसीद |
| `ckSurveyRep` | Spot survey report or assessment | स्पॉट सर्वे रिपोर्ट या आकलन |
| `ckFir` | FIR | FIR |
| `ckClaimForm` | Claim form | क्लेम फ़ॉर्म |
| `ckDischarge` | Discharge voucher | डिस्चार्ज वाउचर |
| `ckAadhaar` | Aadhaar copy | Aadhaar की कॉपी |
| `ckPan` | PAN copy | PAN की कॉपी |
| `ckCheque` | Cancelled cheque | कैंसल चेक |
| `ckOriginals` | Original papers | असली कागज़ |
| `ckPInApp` | In the app | ऐप में है |
| `ckPOffice` | In the office | ऑफ़िस में है |
| `ckPAsked` | Asked for | माँगा गया |
| `ckPGiven` | Handed over | दे दिया |
| `ckPNone` | Not needed | ज़रूरत नहीं |
| `ckFrom` | From {source} | {source} से |
| `ckSrcPolicy` | the policy | पॉलिसी |
| `ckSrcBus` | the bus papers | बस के कागज़ |
| `ckSrcCrew` | the crew record | स्टाफ़ का रिकॉर्ड |
| `ckSrcPhotos` | the accident photos | दुर्घटना की फोटो |
| `ckSrcJobs` | job card bills | जॉब कार्ड के बिल |
| `ckPOfficeSub` | We hold it on paper | हमारे पास कागज़ पर है |
| `ckPAskedSub` | Asked by {who}, letter of {date} | {who} ने माँगा, {date} का पत्र |
| `ckPAskedHeld` | Asked for. In the app, ready to send | माँगा गया। ऐप में है, भेजने को तैयार |
| `ckPGivenMail` | By mail from the app, {date} | ऐप से मेल द्वारा, {date} |
| `ckPGivenHand` | By hand, {date} | हाथ से, {date} |
| `ckPGivenCourier` | By courier, {date} | कूरियर से, {date} |
| `ckPGivenOwnMail` | By mail outside the app, {date} | ऐप के बाहर मेल से, {date} |
| `ckPNoneSub` | Struck off: {why} | हटाया: {why} |

The paper codes of 2.7 map to these names in order: `policy` `ckPolicy`, `fitness` `ckFitness`, `permit` `ckPermit`,
`roadTax` `ckRoadTax`, `puc` `ckPuc`, `rc` `ckRc`, `licence` `ckLicence`, `photos` `ckPhotos`, `bills` `ckBills`, `receipt`
`ckReceipt`, `surveyReport` `ckSurveyRep`, `fir` `ckFir`, `claimForm` `ckClaimForm`, `discharge` `ckDischarge`, `aadhaar`
`ckAadhaar`, `pan` `ckPan`, `cheque` `ckCheque`, `originals` `ckOriginals`; `other` is what was typed.

### 8.2 `next/sheets/claims.js`: the list, the claim, the desk

| id | English | Hindi (draft) |
|---|---|---|
| `ckDesk` | Claims | क्लेम |
| `ckSubNeed` | {n} need someone today | {n} पर आज किसी को काम करना है |
| `ckSubNeedOne` | 1 needs someone today | {n} पर आज किसी को काम करना है |
| `ckSlotSub` | {n} need someone today | {n} पर आज किसी को काम करना है |
| `ckSlotSubOne` | 1 needs someone today | {n} पर आज किसी को काम करना है |
| `ckMailsInRow` | Insurer mails not matched ({n}) | बीमा कंपनी के मेल जो किसी क्लेम से नहीं जुड़े ({n}) |
| `ckWalkN` | Give {n} past claims a next step | {n} पुराने क्लेम का अगला कदम तय कीजिए |
| `ckWalkNOne` | Give 1 past claim a next step | {n} पुराने क्लेम का अगला कदम तय कीजिए |
| `ckSearch` | Search registration or claim number | रजिस्ट्रेशन या क्लेम नंबर खोजें |
| `ckSecUs` | On us, due ({n}) | हम पर, समय आ गया ({n}) |
| `ckSecChase` | No answer, chase due ({n}) | जवाब नहीं, पूछने का समय ({n}) |
| `ckSecNone` | No next step ({n}) | अगला कदम नहीं ({n}) |
| `ckSecWait` | Waiting on them ({n}) | उनके जवाब का इंतज़ार ({n}) |
| `ckClosedNoResult` | No result | कोई नतीजा नहीं |
| `ckRecordH` | What the history says | पुराना रिकॉर्ड क्या बताता है |
| `ckRecIns` | How each insurer treats us | हर बीमा कंपनी हमसे कैसा बर्ताव करती है |
| `ckRecBus` | Buses by number of claims | क्लेम की गिनती से बसें |
| `ckRowT` | {reg} · {insurer} | {reg} · {insurer} |
| `ckNoInsurer` | insurer not known | बीमा कंपनी पता नहीं |
| `ckRowNext` | {step} ({who}) | {step} ({who}) |
| `ckRowNoNext` | No next step | अगला कदम नहीं |
| `ckRowNo` | claim {claimNo} | क्लेम {claimNo} |
| `ckRowNoNo` | no claim number | क्लेम नंबर नहीं |
| `ckRowAge` | {n} days old | {n} दिन पुराना |
| `ckRowAgeOne` | 1 day old | {n} दिन पुराना |
| `ckRowAgeUnknown` | age not known | कितना पुराना, पता नहीं |
| `ckNoMatch` | Nothing matched {q} | {q} से कुछ नहीं मिला |
| `ckEmptySub` | Claims appear here once an accident is told to the insurer, or past claims are brought in. | बीमा कंपनी को दुर्घटना बताने पर, या पुराने क्लेम लाने पर, क्लेम यहाँ दिखेंगे। |
| `ckImportRow` | Import past claims | पुराने क्लेम लाइए |
| `ckSubPast` | {reg} · accident {date} · past claim | {reg} · दुर्घटना {date} · पुराना क्लेम |
| `ckPast` | Past claim | पुराना क्लेम |
| `ckPastFrom` | Brought in from the index sheet on {date} | {date} को इंडेक्स शीट से लाया गया |
| `ckPastClaimNo` | Claim number | क्लेम नंबर |
| `ckPastPages` | Pages in its print file | प्रिंट फ़ाइल के पन्ने |
| `ckPastPapers` | Papers in its folder | फ़ोल्डर में कागज़ |
| `ckPastNoPrint` | Could not be printed | प्रिंट नहीं हो सके |
| `ckFromIndex` | from the index sheet | इंडेक्स शीट से |
| `ckFirstMail` | The first notice: sent {date} | पहली सूचना: {date} को भेजी |
| `ckCloseNoResult` | No result | कोई नतीजा नहीं |
| `ckDone` | Done | हो गया |
| `ckChange` | Change | बदलिए |
| `ckChaseBtn` | Ask for the status | स्थिति पूछिए |
| `ckDoneThey` | They answered: mark done | जवाब आ गया: हो गया दर्ज कीजिए |
| `ckNoneT` | No next step | अगला कदम नहीं |
| `ckNoneWhy` | Nobody owns this claim until it has one. | जब तक अगला कदम तय नहीं, यह क्लेम किसी की ज़िम्मेदारी नहीं। |
| `ckSet` | Set the next step | अगला कदम तय कीजिए |
| `ckProposed` | Proposed next | सुझाया गया अगला कदम |
| `ckUse` | Use this | यही रखिए |
| `ckEarlier` | Earlier next steps ({n}) | पहले के कदम ({n}) |
| `ckEarlierSub` | {who} · set by {name} {date} · {how} {date2} | {who} · {name} ने {date} को तय किया · {date2} को {how} |
| `ckHowDone` | done | हुआ |
| `ckHowChanged` | changed | बदला |
| `ckHandFirst` | Mark the papers handed over first. | पहले कागज़ दिए गए दर्ज कीजिए। |
| `ckDoneToast` | Done. Proposed: {step} | हो गया। सुझाव: {step} |
| `ckNextSaved` | Next step saved | अगला कदम सेव हुआ |
| `ckStepAsked` | Papers asked | कागज़ माँगे गए |
| `ckAskedLine` | {who}, letter of {date}: {n} papers | {who}, {date} का पत्र: {n} कागज़ |
| `ckAskedLineOne` | {who}, letter of {date}: 1 paper | {who}, {date} का पत्र: {n} कागज़ |
| `ckAskedMore` | {n} letters | {n} पत्र |
| `ckStepInvest` | Investigation | जाँच |
| `ckInvestLine` | From {date}: {note} | {date} से: {note} |
| `ckStepDispute` | Dispute | विवाद |
| `ckDisputeLine` | {which}, from {date}: {note} | {which}, {date} से: {note} |
| `ckStepEscalate` | Investigation or dispute | जाँच या विवाद |
| `ckEscalateSub` | Only if it came to that | सिर्फ़ अगर नौबत आई हो |
| `ckStepDoneOn` | Done {date} | {date} को हुआ |
| `ckMissing` | Missing for this claim: {n} | इस क्लेम के लिए बाकी: {n} |
| `ckPapers` | Papers | कागज़ |
| `ckPaperAdd` | Add | जोड़ें |
| `ckSendRow` | Send papers to the insurer or surveyor | बीमा कंपनी या सर्वेयर को कागज़ भेजिए |
| `ckPrintRow` | Print a checklist for a courier or hand delivery | कूरियर या हाथ से देने के लिए सूची प्रिंट कीजिए |
| `ckDrive` | Open its Drive folder | इसका ड्राइव फ़ोल्डर खोलिए |
| `ckDriveWhy` | Google decides who can open it. | कौन खोल सकता है, यह Google तय करता है। |
| `ckNoDrive` | No Drive folder recorded. | कोई ड्राइव फ़ोल्डर दर्ज नहीं। |
| `ckKycNote` | Aadhaar, PAN and cheque copies stay in the office. The app keeps their state, never the copy. | Aadhaar, PAN और चेक की कॉपी ऑफ़िस में रहती हैं। ऐप सिर्फ़ उनकी स्थिति रखता है, कॉपी कभी नहीं। |
| `ckMails` | Mails | मेल |
| `ckMailTo` | To {name}: {what} | {name} को: {what} |
| `ckMailFrom` | From {name} | {name} से |
| `ckMailSub` | {date} {time} · {subject} | {date} {time} · {subject} |
| `ckMailAtt` | {n} attachments, in the company mailbox | {n} अटैचमेंट, कंपनी के मेलबॉक्स में |
| `ckMailAttOne` | 1 attachment, in the company mailbox | {n} अटैचमेंट, कंपनी के मेलबॉक्स में |
| `ckMailOpen` | Open it in the mailbox | मेलबॉक्स में खोलिए |
| `ckWhatNotice` | first notice | पहली सूचना |
| `ckWhatPapers` | papers | कागज़ |
| `ckWhatChase` | status request | स्थिति की पूछताछ |
| `ckNoOffer` | Claim number in the mail of {date}: {number}. Use it? | {date} के मेल में क्लेम नंबर: {number}। इसे रखें? |
| `ckNoUse` | Use it | रखिए |
| `ckNoNot` | Not this | यह नहीं |
| `ckAfterClose` | New mail after closing: {date}, from {name}. | बंद होने के बाद नया मेल: {date}, {name} से। |
| `ckLeaveClosed` | Leave it closed | बंद रहने दीजिए |

### 8.3 `next/sheets/claimwork.js`: next step, papers asked, one paper, investigation or dispute

| id | English | Hindi (draft) |
|---|---|---|
| `ckNextTitle` | Next step | अगला कदम |
| `ckNextWhat` | What happens next | आगे क्या होगा |
| `ckNextPick` | Choose | चुनिए |
| `ckNextOther` | Say what | लिखिए क्या |
| `ckNextWho` | Waiting on | किस पर रुका है |
| `ckNextDue` | Due | कब तक |
| `ckNextChase` | Chase on | कब पूछना है |
| `ckNextHint` | The Inbox raises this claim on that date. | उस तारीख़ को यह क्लेम इनबॉक्स में आएगा। |
| `ckNextFar` | That is {n} days away. Check the date. | यह {n} दिन बाद है। तारीख़ जाँचिए। |
| `ckNextSave` | Save the next step | अगला कदम सेव करें |
| `ckNeedStep` | Choose what happens next. | चुनिए आगे क्या होगा। |
| `ckNeedOther` | Say what happens next. | लिखिए आगे क्या होगा। |
| `ckNeedDate` | Choose the date. | तारीख़ चुनिए। |
| `ckAskedTitle` | Papers asked for | माँगे गए कागज़ |
| `ckAskedWho` | Who asked | किसने माँगा |
| `ckAskedDate` | Date of their letter | उनके पत्र की तारीख़ |
| `ckAskedUsual` | {insurer} usually asks for | {insurer} आमतौर पर माँगती है |
| `ckAskedDefault` | Papers usually asked for | आमतौर पर माँगे जाने वाले कागज़ |
| `ckAskedMoreP` | Other papers ({n}) | और कागज़ ({n}) |
| `ckKycRow` | Stays in the office. Tracked, never held. | ऑफ़िस में रहता है। ऐप स्थिति रखता है, कागज़ नहीं। |
| `ckAskedOther` | Another paper (optional) | कोई और कागज़ (ज़रूरी नहीं) |
| `ckAskedNote` | What the letter says (optional) | पत्र में क्या लिखा है (ज़रूरी नहीं) |
| `ckAskedSave` | Save: {n} papers asked for | सेव करें: {n} कागज़ माँगे गए |
| `ckAskedSaveOne` | Save: 1 paper asked for | सेव करें: {n} कागज़ माँगा गया |
| `ckAskedSave0` | Save | सेव करें |
| `ckNeedWho` | Choose who asked. | चुनिए किसने माँगा। |
| `ckNeedLetter` | Choose the date of their letter. | उनके पत्र की तारीख़ चुनिए। |
| `ckNeedPaper` | Tick at least one paper. | कम से कम एक कागज़ पर टिक कीजिए। |
| `ckAskedSaved` | Saved: {n} papers asked for | सेव हुआ: {n} कागज़ माँगे गए |
| `ckAskedSavedOne` | Saved: 1 paper asked for | सेव हुआ: {n} कागज़ माँगा गया |
| `ckAskedEarlier` | Earlier letters | पहले के पत्र |
| `ckPaperPick` | Which paper | कौन सा कागज़ |
| `ckNoSource` | The app does not hold this paper. | यह कागज़ ऐप में नहीं रखा जाता। |
| `ckPaperState` | Where it stands | अभी कहाँ है |
| `ckGivenDate` | Date handed over | किस तारीख़ को दिया |
| `ckGivenHow` | How | कैसे |
| `ckHowHand` | By hand | हाथ से |
| `ckHowCourier` | By courier | कूरियर से |
| `ckHowOwnMail` | By mail, not from the app | मेल से, ऐप से नहीं |
| `ckNoneWhy` | Why not needed | ज़रूरत क्यों नहीं |
| `ckPaperHist` | Changes | बदलाव |
| `ckPaperHistRow` | {state} · {name}, {date} | {state} · {name}, {date} |
| `ckPaperSave` | Save | सेव करें |
| `ckNeedState` | Choose where it stands. | चुनिए अभी कहाँ है। |
| `ckNeedHow` | Choose how it was handed over. | चुनिए कैसे दिया। |
| `ckNeedWhy` | Say why it is not needed. | लिखिए ज़रूरत क्यों नहीं। |
| `ckPaperSaved` | Saved: {paper} | सेव हुआ: {paper} |
| `ckEscDate` | From | कब से |
| `ckEscNote` | Note | नोट |
| `ckEscWhich` | Which | कौन सा |
| `ckEscGrievance` | Grievance | शिकायत |
| `ckEscOmbudsman` | Ombudsman | लोकपाल |
| `ckEscLawyer` | Lawyer | वकील |
| `ckEscSave` | Save | सेव करें |
| `ckNeedWhich` | Choose which. | चुनिए कौन सा। |
| `adPl_claimNext` | Next step on a claim | क्लेम का अगला कदम |
| `adPl_claimAsked` | Papers asked for | माँगे गए कागज़ |
| `adPl_claimPaper` | One paper of a claim | क्लेम का एक कागज़ |
| `adPl_claimEscalate` | Investigation or dispute | जाँच या विवाद |

### 8.4 `next/sheets/claimmail.js`: send papers, chase, print, mails not matched

| id | English | Hindi (draft) |
|---|---|---|
| `ckSendTitle` | Send papers | कागज़ भेजिए |
| `ckSendTo` | To | किसको |
| `ckSurvMail` | Surveyor's email | सर्वेयर का ईमेल |
| `ckSurvKept` | Kept for {name}'s next claims. | {name} के अगले क्लेम के लिए रखा जाएगा। |
| `ckSendAnswers` | In answer to | किसके जवाब में |
| `ckLetterOf` | Their letter of {date} | उनका {date} का पत्र |
| `ckNoLetter` | No letter | कोई पत्र नहीं |
| `ckSendAtt` | Attached | साथ में |
| `ckSize` | {mb} MB | {mb} MB |
| `ckSendNothing` | None of the papers is in the app. | कोई भी कागज़ ऐप में नहीं है। |
| `ckSendHand` | Following by hand or courier | हाथ से या कूरियर से आएँगे |
| `ckHandSub` | Named in the mail as following | मेल में लिखा जाएगा कि बाद में आएगा |
| `ckSubjPapers` | Claim {claimNo}, {reg}: papers, our ref {ref} | क्लेम {claimNo}, {reg}: कागज़, हमारा रेफ़ {ref} |
| `ckSendBtn` | Send to {name} | {name} को भेजिए |
| `ckWhyNoAddr` | {name} has no email address. | {name} का ईमेल पता नहीं है। |
| `ckWhyNothing` | Tick a paper, or there is nothing to send. | किसी कागज़ पर टिक कीजिए, नहीं तो भेजने को कुछ नहीं। |
| `ckSendingTo` | Sending to {name}... | {name} को भेज रहे हैं... |
| `ckSentPapers` | Sent to {name}: {n} papers | {name} को भेजे: {n} कागज़ |
| `ckSentPapersOne` | Sent to {name}: 1 paper | {name} को भेजा: {n} कागज़ |
| `ckAlreadyPapers` | Sent by {name} at {time}. | {name} ने {time} बजे भेजा। |
| `ckChaseTitle` | Ask for the status | स्थिति पूछिए |
| `ckChaseFor` | Waiting for | किसका इंतज़ार |
| `ckChaseSince` | Since | कब से |
| `ckDaysN` | {n} days | {n} दिन |
| `ckDaysNOne` | 1 day | {n} दिन |
| `ckChaseLast` | Last asked | आख़िरी बार कब पूछा |
| `ckChaseNever` | Not asked yet | अभी नहीं पूछा |
| `ckChaseNoMail` | The app mails only the insurer or the surveyor. Write down a call with Change. | ऐप सिर्फ़ बीमा कंपनी या सर्वेयर को मेल करता है। फ़ोन किया हो तो "बदलिए" से दर्ज कीजिए। |
| `ckSubjChase` | Claim {claimNo}, {reg}: status, our ref {ref} | क्लेम {claimNo}, {reg}: स्थिति, हमारा रेफ़ {ref} |
| `ckChased` | Asked {name}. Next chase {date}. | {name} से पूछा। अगली बार {date} को। |
| `ckPrintTitle` | Checklist for the courier | कूरियर के लिए सूची |
| `ckPrintWhy` | Prints one page in English. Amounts are never printed. | अंग्रेज़ी में एक पन्ना प्रिंट होगा। रकम कभी प्रिंट नहीं होती। |
| `ckPrintBtn` | Print | प्रिंट |
| `ckMarkGiven` | Mark the ticked ones handed over | टिक वाले दिए गए दर्ज कीजिए |
| `ckMarkedGiven` | Marked: {n} papers handed over | दर्ज हुआ: {n} कागज़ दिए गए |
| `ckMarkedGivenOne` | Marked: 1 paper handed over | दर्ज हुआ: {n} कागज़ दिया गया |
| `ckPrintNone` | No papers listed yet. | अभी कोई कागज़ सूची में नहीं। |
| `ckMailsOff` | Reading insurer mail is not set up. | बीमा कंपनी के मेल पढ़ना अभी सेट नहीं है। |
| `ckMailsInTitle` | Insurer mails not matched | जो मेल किसी क्लेम से नहीं जुड़े |
| `ckMailsInN` | {n} mails | {n} मेल |
| `ckMailsInNOne` | 1 mail | {n} मेल |
| `ckMailPick` | This claim... | यह क्लेम... |
| `ckMailPickT` | Which claim | कौन सा क्लेम |
| `ckMailNotClaim` | Not about a claim | किसी क्लेम का नहीं |
| `ckMailMatched` | Put on {reg}'s claim. | {reg} के क्लेम में जोड़ा। |
| `ckMailsNone` | Every mail is matched. | हर मेल जुड़ गया है। |
| `adPl_claimSendPapers` | Send papers | कागज़ भेजना |
| `adPl_claimChase` | Ask for the status | स्थिति पूछना |
| `adPl_claimPrint` | Checklist for the courier | कूरियर के लिए सूची |
| `adPl_claimMailsIn` | Insurer mails not matched | न जुड़े बीमा मेल |

The print page's labels ("Claim papers checklist", "Our reference", "Insurer", "Claim number", "Vehicle", "Date of
accident", "In answer to the letter of", "Paper", "Enclosed", "Remarks", "Sent by", "Date", "Docket number", "Received
by") are a fixed English table in `claimmail.js`, not `W` words, as the gate pass's print labels are (D10).

### 8.5 `next/sheets/claimpast.js`: import and the walk

| id | English | Hindi (draft) |
|---|---|---|
| `ckImpTitle` | Import past claims | पुराने क्लेम लाइए |
| `ckImpWhat` | The index sheet of past claims, saved from Excel as .xlsx or .csv. Nothing is written until you press Bring in. | पुराने क्लेम की इंडेक्स शीट, Excel से .xlsx या .csv में सेव की हुई। "लाइए" दबाने तक कुछ नहीं लिखा जाता। |
| `ckImpChoose` | Choose the file | फ़ाइल चुनिए |
| `ckImpReading` | Reading {name} | {name} पढ़ रहे हैं |
| `ckImpNoCol` | This file has no column called "{col}". Nothing was written. | इस फ़ाइल में "{col}" नाम का कॉलम नहीं है। कुछ नहीं लिखा गया। |
| `ckImpEmpty` | This file has no rows. | इस फ़ाइल में कोई पंक्ति नहीं है। |
| `ckImpWriting` | Writing {n} of {m} | {m} में से {n} लिखे |
| `ckImpStopAsk` | Stop? The claims written so far stay, and running it again finishes the rest. | रोकें? अब तक लिखे क्लेम रहेंगे, फिर से चलाने पर बाकी पूरे होंगे। |
| `ckImpDone` | {n} claims brought in | {n} क्लेम लाए गए |
| `ckImpDoneOne` | 1 claim brought in | {n} क्लेम लाया गया |
| `ckImpDoneSub` | {m} passed over: already in the app. | {m} छोड़े: पहले से ऐप में हैं। |
| `ckImpWalk` | Give them a next step | इनका अगला कदम तय कीजिए |
| `ckImpClose` | Close | बंद कीजिए |
| `ckImpRows` | In the file: {n} rows | फ़ाइल में: {n} पंक्तियाँ |
| `ckImpSettled` | Settled and paid | निपटे और भुगतान हुआ |
| `ckImpClosed` | Closed | बंद |
| `ckImpRejected` | Rejected | नामंज़ूर |
| `ckImpNoResult` | Old, no result | पुराने, कोई नतीजा नहीं |
| `ckImpOpen` | Open | खुले |
| `ckImpBuses` | Buses | बसें |
| `ckImpBusMatch` | Match a bus in the list | सूची की किसी बस से मिलते हैं |
| `ckImpBusOther` | Not in the bus list (kept as written) | बस सूची में नहीं (जैसा लिखा है वैसा रखा) |
| `ckImpBusNone` | No bus written | कोई बस नहीं लिखी |
| `ckImpGaps` | Missing | कमी |
| `ckImpNoDate` | No accident date | दुर्घटना की तारीख़ नहीं |
| `ckImpNoNo` | No claim number | क्लेम नंबर नहीं |
| `ckImpGapsWhy` | These come in, marked as such. | ये भी आएँगे, कमी के साथ दर्ज। |
| `ckImpOddStatus` | Status not understood | स्थिति समझ नहीं आई |
| `ckImpSame` | Already in the app: {n} | पहले से ऐप में: {n} |
| `ckImpSameWhy` | Passed over, never merged. | छोड़े गए, कभी मिलाए नहीं जाते। |
| `ckImpOpenOnly` | The open ones ({n}) | सिर्फ़ खुले ({n}) |
| `ckImpAll` | All ({n}) | सभी ({n}) |
| `ckImpGo` | Bring in {n} claims | {n} क्लेम लाइए |
| `ckImpGoOne` | Bring in 1 claim | {n} क्लेम लाइए |
| `ckWalkTitle` | Give each claim a next step | हर क्लेम का अगला कदम तय कीजिए |
| `ckWalkN2` | Claim {n} of {m} | क्लेम {n} / {m} |
| `ckWalkSaved` | Saved {reg}. | {reg} सेव हुआ। |
| `ckWalkSkipped` | Skipped {reg}. | {reg} छोड़ा। |
| `ckWalkPassed` | Passed over {reg}: {name} set its next step at {time}. | {reg} छोड़ा: {name} ने {time} बजे अगला कदम तय कर दिया। |
| `ckWalkIns` | {insurer} · claim {claimNo} | {insurer} · क्लेम {claimNo} |
| `ckWalkAge` | Accident {date}, {n} days ago | दुर्घटना {date}, {n} दिन पहले |
| `ckWalkNoDate` | Accident date not known | दुर्घटना की तारीख़ पता नहीं |
| `ckWalkStood` | Stood at: {status} | यहाँ रुका था: {status} |
| `ckOldL` | Next step, from the index sheet | अगला कदम, इंडेक्स शीट से |
| `ckWalkPapers` | Which papers were asked for (optional) | कौन से कागज़ माँगे गए थे (ज़रूरी नहीं) |
| `ckWalkNoLetter` | Asked for, letter date not recorded | माँगा गया, पत्र की तारीख़ दर्ज नहीं |
| `ckWalkStop` | Stop for now | अभी रुकिए |
| `ckWalkSkip` | Skip | छोड़िए |
| `ckWalkSave` | Save and next | सेव करें और अगला |
| `ckWalkLeaveAsk` | Leave {reg} without saving? | {reg} को बिना सेव किए छोड़ें? |
| `ckWalkTally` | {saved} saved, {skipped} skipped. | {saved} सेव हुए, {skipped} छोड़े। |
| `ckWalkAgain` | Go through the {n} skipped again | छोड़े गए {n} फिर से देखिए |
| `ckWalkAgainOne` | Go through the 1 skipped again | छोड़े गए {n} फिर से देखिए |
| `ckWalkBack` | Back to the claims | क्लेम पर वापस |
| `ckWalkNone` | Every open claim has a next step. | हर खुले क्लेम का अगला कदम तय है। |
| `adPl_claimImport` | Import past claims | पुराने क्लेम लाना |
| `adPl_claimWalk` | Give each claim a next step | हर क्लेम का अगला कदम |

### 8.6 `next/sheets/claimrecord.js`: one bus's or insurer's claims, the record, the bus row

| id | English | Hindi (draft) |
|---|---|---|
| `ckBusRow` | Claims: {n} | क्लेम: {n} |
| `ckOfN` | {n} claims | {n} क्लेम |
| `ckOfNOne` | 1 claim | {n} क्लेम |
| `ckOfRow` | Accident {date} · {insurer} | दुर्घटना {date} · {insurer} |
| `ckOfRowIns` | {reg} · accident {date} | {reg} · दुर्घटना {date} |
| `ckOfMoney` | · claimed ₹{a} · paid ₹{b} | · क्लेम ₹{a} · मिला ₹{b} |
| `ckOfTotal` | Paid ₹{paid} of ₹{claimed} claimed, over {n} claims with both figures. | ₹{claimed} के क्लेम में से ₹{paid} मिले, उन {n} क्लेम में जिनमें दोनों रकम हैं। |
| `ckOfNone` | No claims. | कोई क्लेम नहीं। |
| `ckRecSpan` | {n} claims, accidents {y1} to {y2} | {n} क्लेम, दुर्घटनाएँ {y1} से {y2} तक |
| `ckHistPart` | Only {n} past claims are in the app. Bring in all of them to read the whole history. | ऐप में सिर्फ़ {n} पुराने क्लेम हैं। पूरा रिकॉर्ड देखने के लिए सभी लाइए। |
| `ckInsResults` | Settled {a} · rejected {b} · closed {c} · no result {d} · open {e} | निपटे {a} · नामंज़ूर {b} · बंद {c} · कोई नतीजा नहीं {d} · खुले {e} |
| `ckInsDays` | Paid in {d} days from the accident (middle value, over {n} claims) | दुर्घटना से {d} दिन में भुगतान (बीच का आँकड़ा, {n} क्लेम पर) |
| `ckInsDaysNone` | Days to pay: not known (no claim with both dates) | भुगतान में कितने दिन: पता नहीं (किसी क्लेम में दोनों तारीख़ें नहीं) |
| `ckInsShare` | Paid {p}% of what was claimed (over {n} claims with both figures) | क्लेम का {p}% मिला (उन {n} क्लेम पर जिनमें दोनों रकम हैं) |
| `ckInsShareNone` | Paid share: not known (no claim with both figures) | कितना मिला: पता नहीं (किसी क्लेम में दोनों रकम नहीं) |
| `ckInsOpen` | ₹{amount} still open | ₹{amount} अभी बाकी |
| `ckInsLeftOut` | {n} claims with no date are left out of the days | बिना तारीख़ के {n} क्लेम दिनों में नहीं गिने गए |
| `ckBusLast` | Last accident {date} | आख़िरी दुर्घटना {date} |
| `ckBusLastNone` | No accident date | दुर्घटना की तारीख़ नहीं |
| `ckBusPaid` | · ₹{amount} paid in total | · कुल ₹{amount} मिले |
| `ckBusGone` | · not in the bus list | · बस सूची में नहीं |
| `ckBusNoneFoot` | {n} claims name no bus and are not counted here. | {n} क्लेम में बस नहीं लिखी, वे यहाँ नहीं गिने गए। |
| `adPl_claimsOf` | Claims of one bus or insurer | एक बस या बीमा कंपनी के क्लेम |
| `adPl_claimInsurers` | How each insurer treats us | हर बीमा कंपनी का बर्ताव |
| `adPl_claimBuses` | Buses by number of claims | क्लेम की गिनती से बसें |

### 8.7 `next/screens/inbox.js`

| id | English | Hindi (draft) |
|---|---|---|
| `ckAttDue` | {reg}: {step}, due today | {reg}: {step}, आज तक |
| `ckAttLate` | {reg}: {step}, {n} days late | {reg}: {step}, {n} दिन देर |
| `ckAttLateOne` | {reg}: {step}, 1 day late | {reg}: {step}, {n} दिन देर |
| `ckAttSub` | {insurer} · claim {claimNo} | {insurer} · क्लेम {claimNo} |
| `ckAttSubNoNo` | {insurer} · no claim number | {insurer} · क्लेम नंबर नहीं |
| `ckAttChase` | {reg}: {who} has not answered for {n} days | {reg}: {who} ने {n} दिन से जवाब नहीं दिया |
| `ckAttChaseOne` | {reg}: {who} has not answered for 1 day | {reg}: {who} ने {n} दिन से जवाब नहीं दिया |
| `ckAttChaseWhy` | Waiting for: {step}. Since {date}. | इंतज़ार: {step}। {date} से। |
| `ckAttMail` | {reg}: new mail from {who} | {reg}: {who} का नया मेल |
| `ckAttMailWhy` | Read it and set the next step. | पढ़िए और अगला कदम तय कीजिए। |
| `ckAttNone` | {reg}: no next step | {reg}: अगला कदम नहीं |
| `ckAttPast` | {n} past claims have no next step | {n} पुराने क्लेम का अगला कदम तय नहीं |
| `ckAttPastOne` | 1 past claim has no next step | {n} पुराने क्लेम का अगला कदम तय नहीं |
| `ckAttPastWhy` | Give each one a next step. About a minute each. | हर एक का अगला कदम तय कीजिए। हर एक में करीब एक मिनट। |

### 8.8 Other files

| File | id | English | Hindi (draft) |
|---|---|---|---|
| `sheets/insurers.js` | `ckInsPapersH` | Papers it usually asks for | यह आमतौर पर कौन से कागज़ माँगती है |
| `sheets/insurers.js` | `ckInsPapersWhy` | Ticked papers start each new claim's paper list for this insurer. | टिक किए कागज़ इस बीमा कंपनी के हर नए क्लेम की कागज़ सूची में पहले से आएँगे। |
| `sheets/insurers.js` | `ckInsFromH` | Its mail comes from (optional) | इसके मेल किस पते से आते हैं (ज़रूरी नहीं) |
| `sheets/insurers.js` | `ckInsFrom` | Addresses, with commas between | पते, बीच में कॉमा |
| `sheets/insurers.js` | `ckInsFromWhy` | Used to match its mails to claims. | इससे इसके मेल क्लेम से जोड़े जाते हैं। |
| `sheets/insurers.js` | `ckInsBadFrom` | This address does not look right: {mail} | यह पता सही नहीं लगता: {mail} |
| `sheets/insurers.js` | `ckInsForward` | Forward insurer and surveyor mail to {address}. | बीमा कंपनी और सर्वेयर के मेल {address} पर फ़ॉरवर्ड कीजिए। |
| `screens/jobcard.js` | `ckJobNote` | Claim open on this bus, survey not done. Photograph the damage before repair, or wait for the surveyor. | इस बस का क्लेम खुला है, सर्वे नहीं हुआ। मरम्मत से पहले नुकसान की फोटो लीजिए, या सर्वेयर का इंतज़ार कीजिए। |
| `screens/jobcard.js` | `ckJobOpen` | Open the claim | क्लेम खोलिए |
| `screens/profile.js` | `ckImportRow` | Import past claims | पुराने क्लेम लाइए |

`ckImportRow` is registered in both `claims.js` and `profile.js` with the same text, which is allowed (2.3).

### 8.9 Existing words used as they are

`clRow`, `clTitle`, `csClaimed`, `csApproved`, `csReceived`, `csNoAmount`, `csCashless`, `csClosed`, `csRowT`, `csAmounts`,
`csCountOpen`, `csNoOpen`, `csEmpty`, `csReadFail`, `poAsOf`, `pcStateSent`, `pcStateTold`, `pcSince`, `pcNotYet`,
`pcClaimNo`, `pcStepSurvey`, `pcStepEstimate`, `pcStepApproved`, `pcStepPaid`, `pcStepSaved`, `pcClaimNoSaved`, `pcInsurer`,
`pcMail`, `pcSubject`, `pcSeeMail`, `pcMailWait`, `pcMailOffline`, `pcCopyTo`, `pcCopyCompany`, `pcNotSet`, `pcChange`,
`pcAttSending`, `pcAttTooBig`, `pcAttLicWhy`, `pcTooBig`, `pcChanged`, `pcNoAnswer`, `pcWhyPerm`, `pcWhyOffline`,
`pcWhyChecking`, `pcWhyNoPreview`, `pcAskAgain`, `pcStopUploading`, `pcReopen`, `pcGone`, `pcClosedSettled`,
`clWhyNoMail`, `attClaimQuietWhy`, `poLeaveYes`, `poLeaveNo`, `poWalkDone`, `shSaving`, `shNotSaved`, `shSavedPhone`,
`shOffline`, `shNotSent`, `shMore`, `shNoOpen`, `shAsk`, `kitDiscardTitle`, and every refusal word of N-UI 8.4.

---

## 9. What a builder must not change, and what he may

**Must not**
- State a rule again. Which group a claim is in, its order, its due state, its proposal, its papers and their order, its
  missing count, its chase date, the import's mapping and matching, the record's medians and shares: `ClaimRules`
  answers. A 14, a 7, a 2, a sort comparator or a median in a `next/` file is a mistake.
- Put a number where the data is not read yet, or write 0 or "₹0" for "not known".
- Redraw a form or the walk, or move the cursor, because a sync arrived. Draw the Claims list while the walk is open.
- Add a file box, a photo, a number field or any contents field to an Aadhaar, PAN or cheque paper, or to any paper.
  Offer "In the app" as a person's choice. Put an ID number in any example, fixture or test.
- Store, fetch, name or link to a file attached to a mail that came in.
- Say a paper is handed over by mail before the server's record says the mail went.
- Add a confirm before Send papers or Chase, let Enter send them, or queue either for later.
- Save a proposal without a press. Carry a next step from one claim to the next in the walk.
- Draw an amount, a total or the insurer record for a reader without `claimMoney`, or anything gated on a cap the role
  does not hold. Add anything to ALLOWLIST.
- Draw a claim row, note or count for the store, a mechanic, the crew manager, a driver or a conductor; or for the office
  while OMD 4 stands.
- Write a claim to the live database from this branch. The import is a tool the owner runs.
- Put a colour, hex or rgba in a component, or a CSS feature the floor check rejects. Animate anything but `transform`
  and `opacity`.
- Weaken a test to go green. The tests changed on purpose are named in section 11; nothing else changes.

**May**
- Split each new file's inside as he likes, if the sheet names and exports in section 11 hold.
- Stack the walk's footer buttons, the import's segmented control, or the card's buttons when the Hindi does not fit.
- Show fewer than 10 earlier next steps, 10 mails, 50 unmatched mails or 20 closed claims before "Show more".
- Merge `claimEscalate` into `claimStep` as one more step with a segmented control, if that saves code. Fields and words
  stay.

---

## 10. Decided here, and raised

### 10.1 Where this differs from the UX doc, or fills a gap it left (these belong back in the UX doc)

1. **`quietClaim` is retired in Next.** UX B keeps "quiet 14 days" for a claim with no next-step date and also raises "no
   next step" for any open claim without one. A next step cannot be saved without a date (UX 6), so both rules describe
   the same claims, and drawing both breaks "one row per claim". `claimNoNext` takes its place.
2. **"A step on us that is due ranks with today's work" could not be drawn as written.** The Inbox has four bands
   (safety, money, waiting, papers) and no "today's work" band. Every claim row sits in band 3, where claims already are,
   longest-standing first; a step on us 7 or more days late gets the `crit` tone. The full A3 order lives on the Claims
   list. Due claims above all waiting work in the Inbox would need a new band, in v2's Attention too.
3. **Past claims with no next step give one counted Inbox row**, not one each (43 rows otherwise). New claims with no
   next step get a row each.
4. **Done opens the step's own sheet when the step has a fact** (claim number, survey, estimate, paid), so the stage stays
   true; otherwise Done writes at once. One more press on those four steps.
5. **The proposal after Done is not saved until "Use this".** Leaving shows "No next step". UX D1 does not say.
6. **Selects, not chips, for the step and "waiting on"** (4.4): sixteen and six choices do not fit at 316 px.
7. **A fourth way of handing over: "By mail, not from the app".** Papers go from someone's mailbox today (UX 2); without
   it the office would record those as "by hand".
8. **The print sheet can mark the ticked papers handed over**, with how and date. UX E3 only prints.
9. **Where unmatched mails and the record screens are reached** (UX does not say): a row at the top of Claims for
   unmatched mails; a group at the foot of Claims for the two record screens. No Inbox row for unmatched mails.
10. **One sheet, `claimsOf`, serves "this bus's claims" (J) and "an insurer's claims" (K1).**
11. **The desk item sits under Money for the owner and Fleet for the supervisor.**
12. **Chase offers no Send for an investigator, lawyer or garage**: the server has no address for them. UX E2 assumes a
    mail can always go.
13. **Closing the import while it writes asks first** (4.12).

### 10.2 Raised

- **Caps.** `claimWork`, `claimMoney`, `importClaims` added to `v2/caps.js` with the defaults in 2.4, and the server strips
  amounts for a reader without `claimMoney` (UX 6). Backend, S1.
- **Server calls this spec draws against** (names indicative): papers-mail preview and send; chase preview and send; a
  flag saying mail-in is set up, with its inbound address; a link to one message in the mailbox, if the provider gives
  one.
- **v2** (4.20): words for the new steps and close in `v2/ui/claims.js`; the new kinds in `v2/screens/attention.js`.
- **`claim` takes `{ claimId }`** for a past claim (2.5); every `incidentId` path stays.

### 10.3 Not known

`UNKNOWN: how long the first draw of Claims (about 300 claims), a claim with 8 papers, and the walk's Save and next take on the slowest office PC. The UX asks stage 2 to measure; there is no code yet. Measured in S1 and S3 on a fixture with 277 past claims.`
`UNKNOWN: whether the company mailbox gives a stable link to one message, for "Open it in the mailbox" (4.3.4).`
`UNKNOWN (UX C4): may repair start before the survey; it decides the job card note's tone (4.18).`
`UNKNOWN (UX H): one National Insurance office or several (4.17).`
`UNKNOWN (UX D4): whether the chain and its gaps are right. The sheets only draw what ClaimRules answers.`
`UNKNOWN ("What is missing" 6): whether insurers accept a cost statement made from job cards. Until answered, only bill pictures are offered as papers and no cost statement is drawn.`
`UNKNOWN (UX 1): who follows up claims. This design serves one person on the office PC's phone layout, and the owner and supervisor at a desk or on a phone.`

---

## 11. Build slices

The UX doc's slices, mapped to the screens and files of this spec. **They land in order** (S1 first), each on the one
before, because S2, S3 and S5 add regions to the same claim sheet; inside a slice, the frontend lead and backend lead
work in parallel. A slice passes when `scripts/predeploy-gate.sh` is green and it has added at least one check that goes
red when its own feature is broken (each shown red once).

### 11.1 The table

| # | Slice | Screens (sections) | Frontend files | Backend files | UX ETA | This spec's ETA |
|---|---|---|---|---|---|---|
| **S1** | Next step and the "today" order | 4.1 Claims list and `claimDesk`; 4.3.1 next-step card and earlier steps; 4.4 `claimNext`; 4.2 Inbox kinds `claimDue`, `claimChase` (opens `claim` until S6), `claimNoNext`; 3 desk item | **Foundation, first commit:** `next/sheets/claimwork.css` (1.4 as it stands), empty stubs of `claimwork.js`, `claimmail.js`, `claimpast.js`, `claimrecord.js`, all five listed in `next/index.html` and `next/sw.js` (cache name up by one); `next/insurewords.js` (2.3, 8.1). **Then:** `next/sheets/claims.js`, `next/sheets/claimwork.js` (`claimNext`), `next/screens/inbox.js`, `next/desk.js` | `v2/caps.js` (three caps); `v2/claimrules.js` (`workList`, `number` inputs, `propose`, `saveNext`, `doneNext`, `defaultDate`, `attentionItems` kinds, the chain table); server: strip amounts without `claimMoney`; `v2/screens/attention.js`, `v2/ui/claims.js` (parity, 4.20) | 2 days | **2.5 days**: the foundation commit and the v2 parity are not in the UX's estimate |
| **S2** | Papers | 4.3.2 steps with papers asked, investigation, dispute; 4.3.3 papers region (without Send and Print rows); 4.5 `claimAsked`; 4.6 `claimPaper`; 4.7 `claimEscalate`; 4.17 insurer's paper list; 4.18 job card note; the Done-opens-a-sheet table (4.3.1) | `next/sheets/claims.js`, `next/sheets/claimwork.js`, `next/sheets/insurers.js`, `next/screens/jobcard.js` | `v2/claimrules.js` (`papersOf`, `saveAsked`, `savePaper`, `saveStep` for invest and dispute, `surveyPending`, the default standard list, the paper sources, `insurerProblem` unchanged) | 2 days | 2 days |
| **S3** | Past claims and the import | 2.5 `claimId`; 4.3.6 past claim body and "No result"; 4.12 `claimImport`; 4.13 `claimWalk`; 4.2 `claimPastNone`; 3 Profile row | `next/sheets/claimpast.js`, `next/sheets/claims.js`, `next/screens/profile.js`, `next/screens/inbox.js` | `v2/claimrules.js` (`importPast`, `walkList`, past-claim keying, status mapping, `noresult` close, `mayReopen` for it); server: accept past claims | 2.5 days | 2.5 days. **Running it** waits on the owner (OMD 1, 9; missing 4) |
| **S4** | History | 4.14 `claimsOf`; 4.15 `claimInsurers`; 4.16 `claimBuses`; 3 bus sheet `busTop` row; 4.1 part 11 | `next/sheets/claimrecord.js`, `next/sheets/claims.js` (part 11 only) | `v2/claimrules.js` (`insurerRecord`, `busRecord`, `claimsOf`) | 1.5 days | 1.5 days |
| **S5** | Papers mail and print checklist | 4.8 `claimSendPapers`; 4.10 `claimPrint`; 4.3.3 Send and Print rows; 4.3.4 Mails group (sent mails) | `next/sheets/claimmail.js`, `next/sheets/claims.js` | Server: papers-mail preview and send, the "handed over by mail" record, surveyor addresses; `v2/claimrules.js` (`sendWhyNot`, `savePapers`) | 2 days | 2 days. Sends for real only after missing 1 and 7 |
| **S6** | Chasing and the daily message | 4.9 `claimChase`; Inbox `claimChase` row now opens it; 4.19 the WhatsApp template | `next/sheets/claimmail.js`, `next/screens/inbox.js` (one line) | Server: chase preview and send, chase date moves on; the daily WhatsApp job (OA 5's rules) | 1.5 days | 1.5 days. WhatsApp waits on missing 8 |
| **S7** | Insurer mail in | 4.11 `claimMailsIn`; 4.3.4 mails that came in; 4.3.5 offers; 4.2 `claimMail`; 4.17 mail-from addresses and the forward line; 4.1 part 3 | `next/sheets/claimmail.js`, `next/sheets/claims.js`, `next/sheets/insurers.js`, `next/screens/inbox.js` | Server: read forwarded mail, match (G1), store sender/date/subject/text only, the flag and address; `v2/claimrules.js` (`insurerProblem` code `badFrom`) | 3 to 4 days | 3 to 4 days |
| **S8** | AI reading of surveyor letters (optional) | Not designed here. It would add one row to `claimAsked` that fills the ticks from a letter, each checked by a person | `next/sheets/claimwork.js` | Server: the reading | 1.5 days | 1.5 days, after its own stage 2 notes |
| (P) | `/uploads` behind a login | Not this feature (OMD 2) | | | 2 to 3 days | Its own pipeline run |

**Totals with this spec's sizes.** S1 to S3, the first useful release: **about 7 working days** after PR #25 merges (the
UX said 6.5; S1 grew by half a day). S1 to S6: about 12. With S7: about 15.5. As the UX says, S1 alone shows nothing with
0 claims live, so S1 and S3 should ship together if the owner wants something to see in the first week.

### 11.2 What each slice must prove (tests, each shown red once)

**S1** (`test_next_claimwork.js`, plus changes to `test_next_owner.js`, `test_next_desk.js`, `test_next_caps.js`)
- `number`: `null` before a pull, with `claims` unread, with `claimnotes` unread; the A3 count after. **Tripwire:** a store
  marked unread draws no 0 in the sidebar, the sub-line or the Money row.
- The list draws `workList`'s four groups in order with their heads, and no group when empty; `next/` holds no sort.
- Rows: next step in words, badge words and tones, "no claim number", "age not known", amounts only with `claimMoney`.
  **Tripwire:** a reader without `claimMoney` gets no `₹` anywhere in the list's markup.
- Next-step card: each case of 4.3.1; Done at once proposes and saves nothing; Use this saves; leaving leaves "No next
  step".
- `claimNext`: hint order; Enter saves from the date box; `isComposing` and `repeat` do not; the step change moves "waiting
  on" only when untouched.
- Inbox: one row per claim with the precedence; `quietClaim` no longer raised; parity with v2 holds. **Tripwire:** drop one
  claim of each new kind from the fixture and the parity test goes red.
- Desk: the item for owner and supervisor, not for the office; its count is the screen's.
- Caps: every id in section 5 for S1's sheets is in the body they draw. Nothing in ALLOWLIST.
- **Measure** the first draw of Claims on a fixture of 320 claims (277 past plus new) and write the number with the
  commit. No target is claimed here.

**S2**
- Papers region: order, missing count, badge per state, struck row. **Tripwire:** an Aadhaar, PAN or cheque row has no file
  box, no "In the app" chip, and no `input` other than ticks and state chips, in every sheet that draws it.
- `claimAsked` saves, sets each paper to Asked for, proposes "Hand over the papers asked for".
- `claimPaper` hint order; "By mail from the app" is never offered.
- Job card note: shown to `logIncident` holders only, never for a mechanic; Save not blocked.

**S3**
- Import: nothing written before the press; a second run writes nothing; a missing column names it and writes nothing;
  the check's counts on a fixture of made-up rows; passed-over rows listed, never merged. **Tripwire:** call the writer
  before the press and the test goes red.
- Walk: nothing carried; a claim set meanwhile is passed over with the name; skip twice; Stop asks only when touched; a
  sync during the walk leaves the form node and cursor as they were and the list behind undrawn.
- Past claim body: hero, facts card, Drive link only with OMD 7, "No result" and Reopen.
- **Measure** Save and next on the fixture and write the number with the commit.

**S4**
- K1: every share and median printed with its base count; "-" and "not known" over no claims; open money only with
  `claimMoney`. K2: grouped by canonical registration; claims with no bus counted in the foot, not in a row. **Tripwire:**
  the whole `claimInsurers` sheet locks for a reader without `claimMoney`.

**S5**
- Send papers: a KYC paper is never in the attached list and always in "following"; Enter does not send; one press, no
  confirm; the device writes no "handed over by mail" before the server record. **Tripwire:** a fixture with a KYC paper
  ticked by hand in the DOM still sends without it.
- Print: the printed markup holds no `₹` and no paper contents; English labels whatever the language.

**S6**
- Chase: no Send for investigator, lawyer, garage; the chase date moves by the gap after it went.
- WhatsApp: no claim sent twice for one due date (server test).

**S7**
- Matched mail stores sender, date, subject, text only. **Tripwire:** a mail with an attachment stores no file and no file
  name.
- Unmatched list, pick, "not about a claim"; the claim-number offer only when the claim has none.

**At the end of S3, and again at the end of S6:** one walk-through in a real Chrome (`next_cdp.js`) at 360 x 740, 1024 x
768 and 1366 x 768, owner and supervisor: open Claims, set a next step by keyboard only, Done and Use this, mark a paper,
import the made-up fixture, walk three claims by keyboard only. Screenshots at each width. Then `scripts/predeploy-gate.sh`
green, and `scripts/check-floor.py next` green.

### 11.3 Tests changed on purpose, and only these

- `test_next_desk.js`: the `claims` item in the owner's and supervisor's lists; `countOf` asks `claimDesk.count`.
- `test_next_caps.js`: the screen `claimDesk`, the new sheets, and the three caps in its tables.
- `test_next_owner.js`: the fixture gains a claim of each new kind; `quietClaim` leaves it on both sides.
- `test_next_frame.js`: the five new files in its load list.
