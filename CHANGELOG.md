# Changelog

What changed in each Vibe Files release, newest first. Each section is also the release's notes.

## 0.1.98 (2026-12-31)

- Browse says when the cabinet has folders that are not in it, such as a client folder someone
  made in Windows Explorer. **Review…** lists them: **Add to Browse…** makes one a client where
  it is, and **Not a client** leaves it out for the whole office. Vibe Files looks in the
  background, so nothing waits for it. **Undo last** takes an added client off its folder.
- **From last year's return…** in To-do lists offers the same PDFs as **Deliver…**: those whose
  file name holds the tax year and the words set on **Admin › Portal › Deliveries**. For a year
  with none named so, it offers those named for the return type (1040) or a "return".
- **Admin › Folder import** leaves a document that has a doc type as it is, and keeps a year
  someone set. Before, importing again could replace them with guesses from file names.
  It no longer lists folders marked **Not a client**.
- **Pages…** in the Viewer opens with no page picked. Only the pages you click or type are
  extracted, deleted or turned. Before, the page on screen was already picked.
- **Extract** and **Split into documents** for the same client always save in the same folder as
  the original PDF. A year typed in **Year** sets the new document's tax year and no longer moves
  it to another folder. Another client's pages go to that client's `Other` folder, as before.
- A button that needs pages says so when none is picked.
- Making a client, from Intake or Browse, no longer stops with "Access is denied" when another
  computer is reading the client list at that moment. Vibe Files tries again for half a second.
  The same goes for the other settings files the office shares. If a file still cannot be saved,
  the message says why in plainer words.

## 0.1.97 (2026-12-23)

Works with Vibe Portal 0.5.9 or later. The Form 8879 change and **Changed in the last … hours**
need 0.5.50 or later: update the portal first.

- Form 8879 signed on the portal is done as soon as the officer signs. There is nothing to
  confirm, and Intake gets one PDF, the signed form. Forms signed by eSignature link or mailed
  back still have **Confirm signed**.
- When the return changes after the officer signed, **Does the signature stand?…** under
  Form 8879 asks whether to keep the signature or have a new one signed.
- New: **Changed in the last … hours** on **Admin › Portal › Deliveries**. It lists the cards a
  client did something on, or that had a problem, open and finished, the newest change first,
  with what changed and when. Type any number of hours from 1 to 720; Vibe Files keeps each
  person's number.
- The date box on Form 8879 now takes in a date the tax program printed there, so the portal can
  cover it with the signing date.
- **Assigned to** says "Nobody (the portal's default)": the portal's Settings now choose who is
  told about a card nobody is assigned to.

## 0.1.96 (2026-12-22)

Works with Vibe Portal 0.5.9 or later.

- New: Vibe Files asks one last question before anything goes to a client or someone outside the
  firm. **Send to client**, **Save** in **Share…**, **Remind now**, **Email the link**, **Send the
  list** and **Send to clients…** each name who it goes to and what goes out. Press **Yes, send**
  (or **Yes, share**, **Yes, remind**, **Yes, email the link**), or **Go back** to send nothing.
- One document is now asked about before it goes to the trash, as two or more already were.
- Placing a legal hold asks for the admin password when the firm has one, as releasing one does.
- When the Viewer cannot save over a document filed in the latest Intake batch, the message now
  names the PC whose batch holds it and points to **Save as…**.
- A copy of the program folder whose `data` folder belongs to another Windows login says once
  which data folder it is using.
- Help: the Admin and admin password pages describe **Open while Admin is locked** and the
  Portal pages; the Third parties page shows the right file path; a new page, **Asked before
  anything is sent**.
- Wording: messages say "1 document", not "1 documents"; Intake's filing summary says "moves on
  this drive" and "moves to another drive"; stray spaces are gone from three captions.

## 0.1.95 (2026-12-22)

Works with Vibe Portal 0.5.9 or later. **Send again** needs 0.5.48 or later: update the portal
first.

- New: **Send again…** in **Deliver…** and **Service agreement…**, for a letter or Form 8879 the
  client cannot open because the portal no longer has its file. Only that item is sent. Letters
  already signed stay signed, and the fee and the rest of the card do not change.
- A letter is made again from its template as it is now, with today's date. Fill in what it asks
  for and preview it first. Form 8879 is taken from the card's return again.
- **Admin › Portal › Deliveries** shows **Send again** in **Step waiting** for a client who is
  stuck this way.

## 0.1.94 (2026-12-21)

Works with Vibe Portal 0.5.9 or later. Renamed documents take their new name on the portal with
0.5.46 or later.

- New: rename a document in the **Browse** list. Select it and press F2, or right-click it and
  choose **Rename**, type the new name and press Enter. The ending, such as `.pdf`, stays. **Undo
  last** puts the old name back. A name the folder already has is refused, and what you typed
  stays to be changed.
- New: with several documents selected, **Rename…** (or F2) can find and replace text in their
  names, as well as name them by a pattern. Every new name is shown first.
- New: a document shared on the portal takes its new name there too, usually within a minute.
  Clients are not told, and the file is not marked new.
- Fixed: the **Rename…** window no longer jumps with every letter typed.

## 0.1.93 (2026-12-21)

Works with Vibe Portal 0.5.9 or later. Update the portal to 0.5.45 first: payment vouchers, the
question about an officer's signature and a signer's contact need it.

- New: send the payment voucher with an amount owed. In **Deliver…**, under **Refund or amount
  owed**, each amount owed has a **Voucher** line. When a page of the return looks like Form 1040-V,
  Form 1041-V or a state's payment voucher, tick it; or turn to any page beside the form and use
  it. Nothing is included unless you choose it. Only that page is copied. The client opens it from
  the amount on their card and from their files, even while the return is locked. Leave it off when
  the tax is paid by direct debit.
- Changed: whoever signs a card and is not on the portal starts ticked to be invited, a spouse
  included. Type the last 4 of their SSN, or untick them.
- New: **Send to client** and **Save changes** ask first when someone who signs will not see the
  card, and say why. A spouse can still sign on the taxpayer's device with a code.
- New: when a return changes after the officer signed Form 8879 on the portal, you are asked whether
  the change needs a new signature, when you save and before **Confirm signed**. Until now the old
  signature could stay on a corrected return.
- New: a signer who has not signed yet is listed on a sent card with their email and mobile. Put a
  missing or wrong one right and press **Save contact**; without one they cannot sign online.
- Fixed: a sent card opened again said its officer had no email or mobile, and could not be saved.
- Fixed: when one person to invite is missing the last 4 of their SSN, nobody is invited to a card
  that then is not sent.
- An invitation sent with a card says the card is waiting.
- Help covers how Vibe Portal 0.5.44 signs Form 8879: when no code is asked, how many codes can be
  sent, and who is told when it is ready.

## 0.1.92 (2026-12-16)

Works with Vibe Portal 0.5.9 or later. Showing the refund or amount owed needs Vibe Portal 0.5.38
or later.

- New: remove blank pages from a PDF. In the Viewer, open **Pages…** and click **Find blank pages**.
  The blank pages are picked and labeled; nothing is deleted until you click **Delete pages**.
- Pages with only faint marks are labeled and not picked. A page with text, a note, a stamp or a
  form field is never called blank. Dust, dark edges and punch holes do not count.
- A client's file keeps its earlier version. A PDF in My Files does not; you are told before the
  first save.
- Changed: when Intake asks whose a file is, the suggested client's button shows the ID that client
  has in the client list, to compare with the ID in the file name.
- Fixed: Intake no longer says an ID is not in the client list when it is.
- Fixed: when several files arrive together, Intake shows them all. Sometimes it showed the first
  and kept the others behind **Refresh**.
- Fixed: a client with a folder that a CSV import leaves out stays in Intake's client list, without
  opening Vibe Files again.

## 0.1.91 (2026-12-16)

Works with Vibe Portal 0.5.9 or later. Showing the refund or amount owed needs Vibe Portal 0.5.38
or later.

- New: the **My Files** tab, beside Browse. Add your own folders and drives, such as `U:\` or
  `S:\CPA`, and work in them as in Windows Explorer: new folder, rename, cut, copy, paste, drag and
  delete. Each Windows login has its own list, and your Windows permissions apply.
- There is no Undo in My Files. A file deleted on this PC's drive goes to the Recycle Bin; on a
  network drive it is deleted for good, after asking.
- Client files stay safe: the cabinet, and any folder with a client folder in it, cannot be
  changed from My Files.
- New: from My Files, **Send to Intake**, **Copy to client** and **Move to client**.
- New: a PDF in My Files opens in the Viewer and saves back to the same file. No earlier version is
  kept; you are told before the first save.
- New: filter a folder, or search everything below it with **Find below**.
- Changed: every list has the same cleaner look: plain names, a thin line under each row and the
  selected row in blue. Lists too wide for the window scroll sideways. Intake's list no longer has
  lines between its columns.
- New: Browse and My Files remember the width of their left and right panes for each Windows login.
- Fixed: copying files in Browse after a cut always pastes a copy.
- Help: a new article, "My Files".

## 0.1.90 (2026-12-15)

Works with Vibe Portal 0.5.9 or later. Showing the refund or amount owed needs Vibe Portal 0.5.38
or later. Update every PC: an older one puts its own sample letters back.

- New: returns not on a calendar year. Choose **Year end** in the client's details; it is December
  31 until you change it. The tax year is still the year the fiscal year begins: the year ended June
  30, 2026 is 2025.
- New: **Year ended** beside Return type in Deliver comes from the client. Change it on one card for
  a short or final year. The card's title and the due dates follow it; check them.
- New: letter fields `{Year end}`, `{Next year end}` and `{Due date}`. The sample engagement letters
  use them. When the due date is not known, the letter asks for it before it can be sent.
- Fixed: the sample engagement letters for a 1040, a gift return and the FBAR gave a due date one
  year too early. Letters you saved as your own are not changed: look in them for "April 15" and
  "December 31".
- Help: a new article, "Returns not on a calendar year".

## 0.1.89 (2026-12-15)

Works with Vibe Portal 0.5.9 or later. Showing the refund or amount owed needs Vibe Portal 0.5.38
or later.

- New: invite people while you deliver. **Deliver…** and **Service agreement…** show who of the
  client is on the portal. Tick someone who is not, type the last 4 of their SSN, and they are
  invited when the card is sent. Someone who already has a portal login is added at once. A client
  not on the portal yet is put there for you. It works for tax returns, statements, other documents
  and agreements.
- New: **Choose…** beside each signer picks from the client's Portal contacts, portal users and
  invitations waiting. **+ Add spouse** adds a second signer.
- New: the federal and state refund or amount owed can be typed on every tax return, not only a
  1040. Due dates start from the return type; check them for a fiscal year or an extension. Only a
  1040's amounts are read from its PDF.
- New: Deliver is as wide as the app and shows the chosen PDF beside the form. Hide it with **»**.
- Fixed: a signer known only by a mobile number typed with dashes or brackets is now found by the
  portal.
- Fixed: Deliver opens at its top, not where you last scrolled.
- Fixed: the PDF beside Deliver shows a return printed again under the same name.
- Help: a new article, "Inviting people and picking who signs".

## 0.1.88 (2026-12-15)

Works with Vibe Portal 0.5.9 or later. Showing the refund or amount owed needs Vibe Portal 0.5.38
or later.

- New: a 1040's refund or amount owed on the client's delivery card, federal and each state.
  **Deliver…** reads the amounts from the return and compares the federal one with Form 1040. You
  check them and tick **I checked these amounts**; without the tick the card shows none. The client
  sees them as soon as the card is sent, even while the return is locked, with the due date and a
  link for how to pay. Clear the link and the card says nothing about how to pay.
- New: a 1099 packet Vibe Files shared by itself comes off the client's portal when its batch is
  undone, when it is deleted, or when it is moved to another client. A moved packet is not shared
  with the new client: Vibe Files tells you, and you share it. A packet you shared by hand stays.
- Fixed: a return replaced on a card before the client could open it no longer appears in the
  client's files, where it could be opened before the fee was paid.
- Fixed: **Save changes** on a sent card with an unpaid fee was refused with "The fee: dollars and
  cents", or set the fee again from today's prices. The fee now stays as it was sent.
- Fixed: a long notice in Browse wraps, and **Dismiss** stays in sight.
- Help: a new article on the refund or amount owed; "1099 packets from Vibe 1099" updated.

## 0.1.87 (2026-12-15)

Works with Vibe Portal 0.5.9 or later. 1099 packets from Vibe 1099 need Vibe Portal 0.5.37 or
later; with an older portal nothing changes.

**Update every PC before Vibe 1099 starts sending packets**, and before ticking the new sharing
setting: an older Vibe Files on one PC can undo the new Intake rule and the setting for all.

- New: 1099 payer packets from Vibe 1099 arrive in `_Portal inbox` with the client uploads. When the
  payer's Client ID in Vibe 1099 is a client here, Intake fills in the client; when it is blank or
  unknown, Intake always asks, even when a client's name is close. Nothing is filed until you press
  **File**.
- New: the doc type **1099s issued**, added once when your portal is set up and kept 7 years.
  Packets are filed in the client's `Payroll` folder for the tax year.
- New: **Admin > Portal > Share filed 1099 packets with the client's portal people**, off unless
  you tick it. It shares each packet, once filed, with the client's active portal logins, never with
  invitations not accepted yet. Admin > Portal says when a packet has waited more than 3 days to be
  shared.
- Fixed: a long client name no longer cuts the Client ID out of an uploaded file's name.
- Help: a new article, "1099 packets from Vibe 1099".

## 0.1.86 (2026-12-13)

Works with Vibe Portal 0.5.9 or later. Files from staff need Vibe Portal 0.5.35 or later.

- Faster: indexing a cabinet for the first time on a PC is about 7% faster and uses less memory on
  a large cabinet.
- Faster: re-reading a client folder, and the weekly sweep, read the client list and each client
  folder's `client.json` fewer times, so they make far fewer trips to the cabinet share.
- Faster: the Intake badge counts the files waiting in the inboxes without asking the share about
  each file separately.
- Faster: the portal's 10-minute check reads the catalog again only when something in it changed.
- Smaller catalog: undo records older than 30 days that can no longer be undone are cut down to a
  small stub when a cabinet opens. Each Intake folder's last batch stays whole, so **Undo last
  batch** still works, and imports and merges keep their own Undo until it is used. Undoing a
  cut-down record says it is too old.

## 0.1.85 (2026-12-12)

Works with Vibe Portal 0.5.9 or later. Files from staff need Vibe Portal 0.5.35 or later.

- Faster: Vibe Files now opens about a third sooner, and indexing a cabinet for the first time on a
  PC is about 20% faster. The program file is larger (about 62 MB) as a result.
- Faster: the audit trail is checked once when a cabinet opens, and only the entries added since the
  last check; the whole trail is still checked once a week. Before, the whole trail was read twice
  at every open.
- Faster: the Sync page and the Browse counts update when something changes, instead of being
  counted again every few seconds. Vibe Files also notices changes made by its own background work
  without re-reading the catalog over and over.
- Faster: **Find documents...** limited to a folder reads an index of the paths instead of every
  document's name.
- Faster: **Filter this folder** in Browse waits until you pause typing (about a third of a second)
  instead of searching after every key.
- Faster: Admin > Devices and Holds are read once when you open them; press **Refresh** to read them
  again.
- Faster: re-reading a client folder skips files that haven't changed, and fingerprints worked out
  for one PC are written to the client folder so other PCs don't work them out again. Filling in
  fingerprints no longer adds entries to the undo list.
- New (off unless you turn it on): Vibe Files can draw its window with the PC's power-saving
  graphics chip. Set `low_power_gpu = true` under `[look]` in `config.toml`, or set
  `VIBE_FILES_LOW_POWER_GPU=1`. It is off by default until it has been tried on a Citrix host.
- Admin > Portal: the timer is now labelled **Fetch uploads every**, since the same fetch also
  brings in files staff send from Vibe Notes.
- Fixed: a portal balance missed because its client folder could not be found is copied at the next
  read, instead of being skipped for good.
- Fixed: a move that fails after creating its destination folder removes the empty folder again, and
  a moved folder in another letter case is shown in its new place right away.

## 0.1.84 (2026-12-11)

Works with Vibe Portal 0.5.9 or later. Files from staff need Vibe Portal 0.5.35 or later.

- New: **files from staff**. Staff can send files to the office from Vibe Notes with **Send to
  Intake**, without choosing a client. Each portal fetch brings them into `_Portal inbox` with the
  client uploads, named `Staff - <Name> - <date sent> - <file name>`. Admin > Portal lists them
  under **Received lately**, marked "(staff)". A portal older than 0.5.35 sends none.
- Intake never reads a client from a staff file's name, even when the file name holds a client
  ID: it asks which client the file belongs to, or proposes one when it recognizes a tax form.
- When Intake files a staff file into a client folder, the `Staff - <Name> - <date sent> - ` part
  is dropped and the file keeps its own name (`scan.pdf`), with the standard rules, any rule that
  uses `{Original}`, and **Original name**. A file of that name already in the folder is handled
  as usual. Who sent it stays in Admin > Portal and the Intake history.
- The files in a ZIP staff sent are unsorted: Intake asks which client each one is for and never
  takes one from the names inside. ZIPs from clients and other ZIPs work as before.
- Safety: a staff file this PC has claimed but not yet moved into the inbox is moved by the next
  fetch instead of being taken for another PC's and deleted, and a download that can't be read
  for a moment (another program holding it, a network hiccup) is kept for the next fetch instead
  of being deleted.

## 0.1.83 (2026-12-10)

Works with Vibe Portal 0.5.9 or later. Sending a section 7216 consent for a Form 1040-series return
needs Vibe Portal 0.5.33.

- New: when you add a bookmark, tick **Suggest a name from the page** and Vibe Files names it from
  the page's heading (scans are read with OCR, if Tesseract is set up). **Suggest** beside a
  bookmark's title while renaming does the same. Lines holding an SSN, EIN or account number are
  never used as a name.
- New: a letter filed as a section 7216 consent (its doc type is a consent or names 7216) goes to
  the portal as a consent, in **Deliver...** and **Service agreement...**. For a Form 1040-series
  return the client may leave it unsigned without holding up the return. A portal older than
  0.5.33 can't do that, so such a send is refused with a message saying so; untick the consent
  letter to send the rest.
- Fixed: **Stop** in **Auto-bookmark...** now also stops OCR of the page it is on, and the
  summary counts the pages it looked at and the pictures OCR could not read.
- Fixed: the bookmark name box in **Auto-bookmark...** was too narrow.
- Fixed: a failure to save your settings showed the wrong message.

## 0.1.82 (2026-12-09)

Works with Vibe Portal 0.5.9 or later.

- New: **bookmarks in the Viewer**. The strip left of the page switches between **Pages** and
  **Bookmarks**. Click a bookmark to go to its page; the one for the page you are on is highlighted.
  A PDF made by **Combine** opens on its bookmarks.
- New: add a bookmark with **+ Add bookmark for page N**, or right-click a page and choose **Add
  bookmark here...**. Right-click a bookmark to **Rename** or **Delete** it, or add one under it.
  Bookmark changes are saved with **Save** (a new version; the old one is kept) or **Save as...**.
- New: **Auto-bookmark...** reads every page (scans with OCR, if Tesseract is set up), finds the
  W-2s, 1099s, 1098s, SSA-1099s and K-1s, and proposes a bookmark for each, grouped by kind. Check
  the list, change any title, untick what you don't want, then **Add**.
- Changed: a PDF protected only against changes (an owner password, as some brokerage statements
  are) can now be annotated, flattened, compressed, OCR'd, bookmarked, redacted, split, merged and
  have its pages changed, as form filling already could. The file is saved without that
  protection; the previous version keeps it. A PDF that needs a password to open is still refused.

## 0.1.81 (2026-12-08)

Works with Vibe Portal 0.5.9 or later. Access levels need Vibe Portal 0.5.32.

- New: each client has an **access level** from 1 to 3, set in the client's details. It decides what
  the client sees of your staff in Portal messages: 1, names and titles; 2, also their email; 3, also
  their direct line and extension. For a client at level 2 or 3 you can choose the **default
  contact** picked first when the client writes to the firm. A change goes to the portal at once; if it
  can't be sent, the client's details say so with **Retry**. **Admin > Portal > Send access levels to
  Portal** sends every client that has one set. A client you never set a level for keeps what the
  portal has.
- Changed: under **Assigned to** in **Deliver...** and **Service agreement...**, the note now warns
  when the person assigned is no longer on the portal's staff list (the client then chooses who to
  write to), dims when the delivery or agreement can't be changed, and says when the portal's staff
  list could not be read instead of showing no one.
## 0.1.80 (2026-12-07)

Works with Vibe Portal 0.5.9 or later. The new line below needs Vibe Portal 0.5.30.

- New with Vibe Portal 0.5.30: on the portal, a client can write to the delivery's **Assigned to**
  person from the card ("Questions or a problem?"), and the message arrives in Vibe Notes. In
  **Deliver...** and **Service agreement...**, a line under **Assigned to** says who gets those
  questions, or warns when that person isn't set up in Vibe Notes (the client then chooses from
  the firm's other staff).

## 0.1.79 (2026-12-06)

Works with Vibe Portal 0.5.9 or later. Best with Vibe Portal 0.5.27, which answers a to-do list sent
to many clients at once and sends a secure link's email ahead of bulk notices.

- Fixed: resending an invitation made before the portal asked for the last 4 of the SSN failed. It
  now uses the last 4 from your client CSV when one was imported since Vibe Files opened (Taxpayer
  and Spouse), or asks for it on that person's line. One failed resend no longer stops the others.
- Fixed: the last 4 of the SSN must be exactly 4 digits; Vibe Files says so before sending.
- Changed: sending a to-do list, its reminder, or a secure link waits up to 5 minutes for the
  portal. If it still runs out of time, Vibe Files says the portal may have done it and to check
  before sending again; a secure link that may have gone out is kept in the audit trail.
- Changed: a to-do list now says it is "going to" the people who will be told, not that they were.

## 0.1.78 (2026-12-04)

Works with Vibe Portal 0.5.9 or later. Inviting people on Vibe Portal 0.5.23 or later needs 0.1.77
or this version.

- Changed: **Import clients CSV...** also reads the last 4 of the taxpayer's and spouse's SSNs, under
  **Portal contacts**. Bulk invites, single invitations for a Taxpayer or Spouse, and approving a
  request for access all use them. They are not saved: import again after restarting Vibe Files. The
  separate SSN CSV button on **Invite from client list** is gone.

## 0.1.77 (2026-12-03)

Works with Vibe Portal 0.5.9 or later. **Vibe Portal 0.5.23 needs this version to invite people:
update the portal and every PC the same day.**

- New with Vibe Portal 0.5.23: clients sign in with a PIN they choose. Inviting someone, or
  approving a request for access, asks for the last 4 of their SSN, which they confirm when they
  accept. **Invite from client list** reads it from a CSV you choose; only the last 4 digits are
  read, and they are not saved in Vibe Files. People without one are left out and say so.
- New with Vibe Portal 0.5.23: **Copy link** in **Send secure link...**, for banks that block the
  portal's emails. Paste the link into your own email; the code is texted to the mobile number you
  give, or shown for you to read to them by phone.
- Changed with Vibe Portal 0.5.23: an invitation with an email and a mobile number goes to both.

## 0.1.76 (2026-12-03)

Works with Vibe Portal 0.5.9 or later; one-time payments need 0.5.22.

- New: documents can be sent to B2 while a push is running. **Push the selected document now** and
  **Push the documents shown now** in Browse stay available, and sharing a document or sending a
  secure link no longer waits for the push. Each send has its own progress and **Stop** on the
  Sync tab, and Browse says when it is done.
- Changed: two computers working in the same cabinet folder no longer write B2's list of documents
  at the same moment. Update every PC.
- New with Vibe Portal 0.5.22: a payment a client makes by invoice number (**One-time payments**,
  in the portal's Settings › Payments) is listed under Balances once paid, and its receipt is filed
  like any other.

## 0.1.75 (2026-12-03)

Works with Vibe Portal 0.5.9 or later; no portal update needed.

- Fixed: Intake: **Change…** is beside the client on every row that has one, so a file's client
  can be changed as often as needed before it is committed. It used to go away once you picked a
  client or the file's ID matched one.
- New: Intake: a copy's client can be changed on its row. Before, the copy had to be removed and
  added again.
- Changed: the client search in Intake opens ready to type in.
- Fixed: a new catalog opened by several windows at the same moment could fail to open in one of
  them.

## 0.1.74 (2026-12-02)

Works with Vibe Portal 0.5.9 or later; no portal update needed. Update every PC: an older
version prints consents in the smaller type, leaves out a block ticked Tiers or No tiers, and
does not keep or use the fill-ins typed for a client.

- Changed: a letter filed as a **§7216 consent** prints at 12 point. Other letters stay at
  10.5 point. Consents run longer; look at one with **Preview…**.
- New: in the letter editor, under **This block**, a block can be ticked **Tiers** or **No
  tiers**. In an agreement it then prints only when the client chooses a tier, or only with
  fixed fees. This lets one agreement say its fee both ways.
- New: the fill-ins typed for a client under **Fill in for this client** in Service agreement…
  are kept when the agreement is sent. The next agreement for that client starts with them.
- Changed: Agreements for many clients uses the fill-ins kept for each client. A client whose
  letters have a fill-in nothing was typed for before is left out and named, and the others
  are sent. Before, one such letter stopped the whole run. Only fill-ins typed from this
  version on are kept, so the first bulk run after updating still leaves those clients out.
- Changed: a sample consent is offered only for a return or service you have no consent of
  your own for. **Import letters…** no longer removes a sample consent, and one it removed
  before is put back once.

## 0.1.73 (2026-12-01)

Works with Vibe Portal 0.5.9 or later; agreements with tiers need 0.5.17, and 0.5.19 is the one
to have for them (its payment step lists only the tier the client chose). Update every PC: an
older version does not know a return or service can be hidden and lists the hidden ones too.

- New: **Admin › Returns and services**: the one list of returns and services that letters,
  pricing plans and agreements offer. **Hide** takes one off every list without changing a
  letter or agreement that already names it; **Show hidden** brings it back. **+ Add return…**
  and **+ Add service…** add the firm's own. **Rename…** changes one of the firm's own in every
  letter and plan that uses it. **Remove** is offered once nothing uses the name. The ones built
  in can be hidden, not renamed or removed.
- New: the Agreement window says which tier the client chose.
- Changed: **Preview letters…** for an agreement with tiers opens one PDF with every tier's
  letters, says which pages are each tier's, and has a bookmark for each letter. Before, a
  viewer opened for each tier and letter.
- Changed: Deliveries, **Show finished**, also lists anything finished in the last 30 days,
  whatever its season.
- Fixed: Agreements for many clients renews an agreement sent **Sign only** as Sign only. It was
  refused for having no fee.
- Fixed: Agreements for many clients says a client's tiers in words; it showed $0.00.
- Fixed: Balance owed: with **Hold the client's files until this is paid** ticked, **Post to
  portal** was below the window's edge. The window is taller.
- Fixed: the letter editor's Preview fills in `{Service level}`.

## 0.1.72 (2026-12-01)

Works with Vibe Portal 0.5.9 or later; no portal update needed. Update every PC before using
underline in a letter: an older version prints the `++` marks as written.

- Changed: the letter editor (Admin › Portal › Letter templates) is rearranged. Above the page:
  the formatting buttons, the Insert menus, **Move up**, **Move down** and **Remove** for the
  block the cursor is in (now tinted on the page), then **Preview…** and **Save**. The letter
  list has **Find a letter**, **Hide samples**, groups that fold, and scrolls on its own. On the
  right, **Kind** and **Filed as** are lists to choose from (Filed as: the cabinet's doc types),
  and return types and services are in columns. The list of field buttons is gone: use
  **Insert field**.
- New: **U** underlines the selected words (`++words++` in the text), drawn on the printed
  letter.
- New: choosing another letter, a new letter or a copy while the open letter has changes not
  saved asks first: **Save changes**, **Discard changes** or **Keep editing**. Before, the
  changes were lost without a word.
- Fixed: a `*` in a client's or the firm's name (as in "A*Star") made the rest of the paragraph
  italic on the printed letter. Names and other filled-in values now print exactly as written.
- Changed: Import letters… has a Cancel button before a folder is read.

## 0.1.71 (2026-12-01)

Works with Vibe Portal 0.5.9 or later; no portal update needed.

- Changed: **Import letters…** opens on the folder **Letters to import** beside the program
  (`vibe-files.exe`), makes it if it is not there, and reads it at once: put the letter files
  there, the same place on every PC. **Choose folder…** still picks any other folder. Installed
  for all users, the folder is under Program Files and needs an administrator to fill it.

## 0.1.70 (2026-12-01)

Works with Vibe Portal 0.5.9 or later; no portal update needed. Update every PC before importing
letters: an older version does not know a letter can be for individuals or businesses only.

- New: Admin › Portal › Letter templates has **Import letters…**. Choose a folder of letter files
  and it lists each one: what it is for and whether it is new, updates a letter imported before
  or has a problem. Tick the letters to import and the sample letters they take the place of;
  **Preview…** shows one first. Nothing is saved until Import; each letter saved is a new version.
  A service a letter is for and the cabinet does not have is added. Help: Importing letters.
- New: a letter can be **Offered to** everyone, individuals only or businesses only (under This
  letter), so an individual and a business version of the same letter are each offered to the
  right clients.
- New: Admin › Portal › To-do templates has **Add starter templates…**: lists of what a client
  sends for the preparation of a 1040, 1041, 1065, 1120, 1120-S or 990 (documents to upload and
  questions to answer, none required). Tick the ones you want; they are added to your portal as
  templates of your own, to edit before sending.

## 0.1.69 (2026-12-01)

Works with Vibe Portal 0.5.9 or later. **Client entries in a letter** and **agreement tiers** need
Vibe Portal 0.5.17 (update the portal first); with an older portal, Send says so and nothing is
sent. Everything else here needs no portal update.

- New: **client entries in a letter**. A letter the client signs on the portal can ask them to
  type a line of text, tick a box or give their initials before signing. In Admin › Portal ›
  Letter templates press **Insert client entry**, or type a code on a line of its own, such as
  `{#TP-text:Enter the banker's email}`. The client fills them in under **Before you sign**; the
  answers print on the signed letter and are listed in the record Intake files. Printed for a
  paper signature, an entry is an empty box or line. Help: Client entries in a letter.
- New: **agreement tiers**. An annual service agreement can offer tiers the client chooses from
  (such as Essentials, Advantage, Concierge), each with a one-time and a monthly price, a
  Recommended mark and optional add-ons. Make the plan in Admin › Portal › Pricing plans ›
  **Agreement plans**; in Service agreement… choose **Tiers the client chooses from**. The client
  chooses, signs the letter made for that tier, then pays. Next year's agreement, one at a time or
  many at once, starts from the plan of the same name for the new year. Help: Agreement tiers.
- New: Admin › Portal › **Third parties**, a list of the banks, lenders and others the firm sends
  documents to. In Send secure link…, **Find a party** fills the recipient, and a recipient typed
  for the first time can be saved to the list. The client's consent is still ticked for every link.
- New: Deliver… shows both fee locks as ticks: **Tax return opens only after the fee is paid** and
  **Form 8879 can be signed only after the fee is paid**. To let the client read the return but
  hold the signature for payment, leave the first off and the second on. What a new card starts
  with is set in Admin › Portal › Deliveries.
- New: Admin › Portal › Deliveries has **A tax return's file name contains** (`tax_return` unless
  changed). Deliver… starts on the PDF whose file name holds the tax year and those words.
- New: for a business, the signer's name, **Title**, email and mobile typed in Deliver… or a
  service agreement are kept in the client's Portal contacts when it is sent, so the next one
  starts from them.
- Changed: Deliver…'s **Return type** starts from the client's **Entity type** instead of always
  1040.
- Changed: Admin › Portal › Invite from client list has **Import clients CSV…**, which opens the
  import at the email and cell columns.
- Fixed: an upload that Intake had filed could stay listed as fetched and not filed. It is now
  seen as filed sooner, from any PC's Intake, and **Fetch again** waits while Intake is still
  filing. A row that stays although the file is in the client's folder can be cleared with
  **Mark as filed…**.
- Fixed: the red start-up line "Sync: last exchange N days ago" showed on a PC that does not do
  the syncing. It no longer shows when another computer sent the cabinet to B2 within the week.

## 0.1.68 (2026-11-28)

Works with Vibe Portal 0.5.9 or later. **Also send by text** needs Vibe Portal 0.5.15 (update the
portal first); with an older portal the box is not shown. Vibe Portal 0.5.15 also adds
**Settings › Messages to clients** (the firm's own wording of every email and text, branded client
emails, and Messages sent with Resend) and makes texts opt-out: clients with a mobile number are
texted as well as emailed unless they turn texts off on the portal or reply STOP.

- New: **Also send by text** on Deliver…, a service agreement and Balance owed: the notice and its
  reminders go by text too, even to someone set to email only on the portal's People page (never
  to someone who turned texts off). It starts as the portal's Texts to clients says and is kept
  with the item once sent.
- Changed: the preview of the message sent when someone is given a client uses the portal's new
  default wording.

## 0.1.67 (2026-11-28)

Works with Vibe Portal 0.5.9 or later; no portal update needed. Vibe Portal 0.5.14 adds
**Settings › Texts to clients**: the client notices always texted as well as emailed (a tax
return delivered and a balance owed start ticked).

- New: when the IRS changes a business e-file authorization, Admin › Portal › Deliveries ›
  **E-file authorization forms…** can fix it. **Set boxes…** places a form's signature and
  date boxes by hand on a PDF of it, used on that form whatever its revision (**Use the words**
  goes back). The built-in forms' words (8879-CORP, 8879-S, 8879-PE, 8879-F) can be changed
  too; **Built-in words** puts them back.

## 0.1.66 (2026-11-28)

Works with Vibe Portal 0.5.9 or later; no portal update needed. Vibe Portal 0.5.13 opens the tax
return card's **View** in the portal's own viewer, as Files from the firm does.

- New: the **Sync** tab has the **Portal uploads** line Intake has: **Fetch uploads now** (no
  admin password), when this PC last fetched, and how often it fetches.
- Changed: the help, and the hover text on **Business 8879s can be signed on the portal**, no
  longer say that signing without an eSignature service's identity questions is the firm's
  decision (the firm has decided).

## 0.1.65 (2026-11-28)

Works with Vibe Portal 0.5.9 or later. Signing a business return's Form 8879 on the portal needs
Vibe Portal 0.5.12 (update the portal first); with an older portal Deliver… says so.

- New: business 8879s signed on the portal. Admin › Portal › Deliveries has **Business 8879s can
  be signed on the portal** (off until an admin ticks it) for 1120, 1120-S, 1065 and 1041 returns
  and the firm's own return types marked **Its 8879 can be signed on the portal**. **E-file
  authorization forms…** lists the federal forms Vibe Files looks for (8879-CORP, 8879-S, 8879-PE,
  8879-F) and takes a state's (its title words, and the words by its signature and date lines),
  with **Test on a PDF…**.
- New: Deliver… **Sign on the portal**: Vibe Files finds the 8879 pages in the client's filed 8879
  or in the return by their printed words, places the officer's signature and date boxes, and shows
  them in **Preview and place…** (drag a box; **Leave this page out**). The officer signs on the
  portal, signed in as themselves, with a code sent as they sign, drawn or typed. The signed 8879,
  with its record, comes back to Intake as **8879 e-file authorization** in Income Tax\{Year};
  staff press **Confirm signed** as before. Whether a business 8879 may be signed without the
  identity questions of an eSignature service is the firm's decision.
- New: help article **Business 8879s signed on the portal**.

## 0.1.64 (2026-11-27)

Works with Vibe Portal 0.5.9 or later; no portal update needed.

- Changed: a saved search in Browse's tree shows no count until it is opened (it showed 0 before
  it had run).
- Fixed: Legal holds and Disposition said "1 documents" (a hold's line, "Approve 1 documents for
  destruction?" and a run's line).
- Fixed: the Viewer's Find said "4 matches on 1 pages".
- Fixed: Merge into…'s "Last merge" line showed the date in UTC, a day ahead in the evening; it
  now shows the local date and time.

## 0.1.63 (2026-11-27)

Works with Vibe Portal 0.5.9; no portal update needed. Vibe Portal 0.5.10 and 0.5.11 add printing
a Form 8879 report on its own office printer (the portal's Settings › Printing) and keep a short
log on a record's first page.

- Fixed: Intake's **New client…** on a row made the client and its folder, but the row could then
  say "A folder named … already exists but isn't bound to this client" until Rescan root. The
  row now files into the new folder.
- Fixed: two pairs of print capture rules (UltraTax CS · Organizer and Extension) shared an ID,
  so on Intake › Rules the two rows shared one drag handle.
- Changed: Admin › Portal › Agreements shows a run's result in amber when a client was skipped or
  the run was stopped (green only when every ticked client was sent). The Annual service
  agreements help says when a changed monthly amount is not carried over.
- Fixed: Intake's Just filed said "Details set on 1 documents."

## 0.1.62 (2026-11-27)

Update the portal to Vibe Portal 0.5.9 too (its fix below); Vibe Files works with 0.5.8.

- Changed: Deliver…'s Form 8879 choice says **eSignature link** (no product name).
- Fixed: Deliver…'s **Signed on paper…** for the letters was not shown once the letters were sent,
  the only time it can be used (Mark ticked signed on paper on Admin › Portal › Deliveries
  worked).
- Fixed (Vibe Portal 0.5.9): a step marked signed on paper before anyone of the client had a
  portal login made no step PDF, so no record reached the client's Delivery folder. It is now
  made and fetched as from "The firm". The same for receipts with nobody to file them under.

## 0.1.61 (2026-11-26)

Works with Vibe Portal 0.5.8; no portal update.

- New: **Assign new cards to** in Admin › Portal: a new Balance owed…, Deliver… or Service
  agreement… card starts with this staff member in Assigned to (change it on any card). A client
  they cannot see on the portal starts with Nobody, and the window says so.
- New: a letter's `[…]` fill-ins can be typed for one client under **Fill in for this client**
  below each ticked letter in Deliver… and Service agreement…; Preview letters… and Send use them,
  the template is not changed. The Terms and Conditions' own fill-ins stay in their template.
- New: Admin › Portal › Balances, Deliveries and Organizers are grids: drag a column's edge to
  resize it, click a heading to sort (again to reverse), and type in **Filter** to keep the rows
  with every word typed. Ticked actions act on the rows shown. Widths and sort are kept on this PC.
- Fixed: stray gaps in two captions (the Portal inbox note, "No client has an agreement to renew").

## 0.1.60 (2026-11-26)

Update the portal to Vibe Portal 0.5.8 first; with an older portal the new choices below say to
update it.

- New: **Signed on paper…** in Deliver…'s Letters to sign and Form 8879 sections marks the step
  done when the client signed on paper, with a note in the card's log and step PDF.
- New: Form 8879 **How it is signed**: the UltraTax eSignature link, **Pick up and sign at our
  office**, or **We mailed the return** (the client has I've mailed it back). Office and mail need
  no link.
- New: **Mark ticked signed on paper…** on Admin › Portal › Deliveries marks each ticked card's
  letters or Form 8879 signed with one note; cards waiting on something else are skipped by name.
- New: a finished card opens in Deliver… read-only, with **Revise the return…** (it opens again,
  the fee stays paid) and **Send another** (Fee starts unticked when the last fee was paid). The
  client panel keeps the finished card's line.
- New: a balance that holds the client's files leaves the documents of a paid delivery open.
- Fixed: sending a corrected return after the client paid failed (the fee was sent again and
  refused); the fee is now left as it is.
- Help: Paper signatures and corrected returns.

## 0.1.59 (2026-11-26)

Update the portal to Vibe Portal 0.5.7 as well: with 0.5.6, sending a financial statements or
other document card failed ("A document could not be put on the card").

- Fixed: Admin › Portal › Deliveries said a card whose documents open only after the fee is paid
  was waiting on its locked documents; it now waits on the fee, can be ticked for Remind ticked,
  and is listed under Payment due.

## 0.1.58 (2026-11-26)

This needs Vibe Portal 0.5.6 or later for its new features. Update the portal first, then every
PC: an older Vibe Files lists only tax return cards and would file a statements card's PDFs as a
tax return's.

- New: **Deliver…** (was Deliver tax return…) sends more than a tax return. Choose the Kind:
  Tax return, Financial statements, or Other document (type its name). A card can carry several
  PDFs; each shows Opened once the client opens it, and the step is done when every one is.
  Financial statements' PDFs are filed in `Financials\<year>\Delivery`, other documents' in
  `Other\<year>\Delivery`.
- New: **Documents open only after the fee is paid**, a tick on the fee. The client sees the
  documents' names locked until they pay (a bank payment started opens them).
- New: **Hold the client's files until this is paid**, a tick on Balance owed. While the balance
  is due the client sees their files listed but cannot open, download or send them on; paying,
  Clear balance or the balance's removal releases them.
- New: **Remind ticked** on Admin › Portal › Deliveries: tick rows (or Tick all shown, Tick
  waiting too long) and each client is reminded, 20 at a time with a minute's pause.
- Admin › Portal › Agreements lists only clients with an agreement to renew.
- Fixed: the pricing plan add-on boxes were too narrow to read.

## 0.1.57 (2026-11-26)

This needs Vibe Portal 0.5.5 or later. Update the portal first, then every PC.

- New: **Service agreement…** in a client's details. The client signs an annual agreement on the
  portal without a tax return: a letter for each service (tax, bookkeeping, payroll, advisory),
  the firm's Terms and Conditions in each letter, signed by the right people for the client's
  entity type, the partner's name printed. Each service can have a one-time fee, a monthly
  charge, or both; the client pays once and the monthly charge runs until it is stopped.
  **End engagement…** sends the closure letter and stops the charge.
- New: **engagement letter templates** made from the AICPA Annual Tax Compliance Kit, and
  sample bookkeeping, payroll and advisory letters. They are samples: have your attorney review
  your wording before use. A letter with a [fill-in] left in it is not sent.
- New: **Admin › Portal › Agreements**. The firm's partners, and next year's agreements sent to
  many clients at once from their last ones, in groups with a pause and **Stop**.
- **Deliveries** now lists agreements too, with filters by the step waiting and by kind, a
  **Monthly charge** column, **Show finished**, and your own number of days for "waiting too
  long".
- New: **Admin › Portal › Organizers**. Import your online organizer app's export (Stanford Tax);
  each row is matched to a client and, once you confirm, the client's organizer link shows on
  their portal home page. Their people can be told by email or text, once.
- The portal can print a receipt at the office when a client pays online, through Vibe Print.
  It is set up on the portal's staff page, **Settings › Printing**.
- Signed agreement and delivery PDFs, and monthly receipts, are filed by Intake in the client's
  folders.

## 0.1.56 (2026-11-25)

This needs Vibe Portal 0.5.4 or later. Update the portal first, then every PC. Both new features
are off until you turn them on, on the portal and in **Admin › Portal**; the portal's
`docs/firm-setup.md` walks through setting up Stripe (in test mode first).

- New: **Balance owed**. Post an amount a client owes from the client's details; the client pays
  it on the portal by card or bank account, into the firm's own Stripe account. Reminders, a
  person told of each payment, a card fee if you charge one, and a **Payment receipt** PDF filed
  in the client's `Billing` folder. **Balances** lists them by month.
- New: **Deliver tax return…**. The client's portal home page gets a card for their return that
  walks them through up to five steps: sign the letters, review the return, choose a package,
  pay the fee, and sign Form 8879 (through UltraTax's eSignature link). Each finished step's PDF,
  with a log of who did what, when and from where, is filed in `Income Tax/<year>/Delivery`.
  Steps can wait for earlier ones; a revised return reopens its steps. **Deliveries** lists every
  open delivery and the step it waits on.
- New: **Admin › Portal › Letter templates**. Engagement letters, consents and package addenda,
  edited on the page as they print (headings, bold, lists, tables, fields, signature blocks),
  and signed on the portal by the taxpayer and spouse or an officer. The samples are a starting
  point only: have your own wording and your attorney's review in place before use. **Preview**
  with invented people or one of your clients. **New return type…** adds your own (990, 1041,
  a state return).
- New: **Admin › Portal › Pricing plans**. Packages compared side by side, with prices worked out
  from the client's return fee, and add-ons (drag to reorder). **Used by** lists the deliveries
  sent with a plan's prices.
- Faster with many deliveries: the Deliveries page draws only the rows on screen, and copies of
  deliveries into client folders no longer freeze the window.

## 0.1.55 (2026-11-24)

Most of this needs Vibe Portal 0.5.2 or later; **Admin › Portal** says when the portal is older.
Update the portal first, then every PC.

- New: **Portal contacts**. In **Import clients CSV…**, choose the columns with the taxpayer's
  and spouse's name, email and cell. They are kept in the cabinet, so the CSV is not needed
  after the import. Type or fix them in a client's panel (**PORTAL CONTACTS**): what you type is
  kept over later CSVs.
- Before a re-import changes anything, **Changes in this CSV** lists new, renamed and changed
  clients, the clients the CSV leaves out, and changed contacts.
- New: **Admin › Portal › Invite from client list**. Invite many clients at once. A joint couple
  gets two logins (one in both names when they share an email), a business contact is invited
  as Owner, and nobody who is already on the portal or invited is sent another invitation.
  Invitations go out 20 at a time with a minute's pause, so your email provider does not take
  them for spam (both can be changed), and **Stop** ends a run. **Search**, Show and Partner
  narrow the list; **What they receive** shows the message as it is sent.
- **Access requests** are now matched with the clients by the email or cell the person
  confirmed: approve them for every client they belong to in one click, each with its role
  (Spouse at the 1040, Owner at the LLC). A request that only matches by name, or whose date of
  birth differs, asks how you checked first. Approving can share chosen documents with them
  (Admin › Portal picks the doc types and years) and keep their confirmed contact. The footer
  says when requests are waiting, on every PC.
- **Share on portal**: someone invited who has not accepted can be given the documents and sent
  the invitation again in one Save; **Send invitation and share** invites and shares in one step;
  an email or cell that already has a portal login is recognised and added at once.
- Merging a duplicate client, or merging cabinets, brings the client's Portal contacts along.
- New: **Delete client…** for a client with no documents, in its panel and on right-click in
  the tree: its empty folder goes and it leaves the client list and the client CSV. **Undo
  delete** in Browse puts it back. The portal is not changed.
- The portal (0.5.2) can also send to-do notices and reminders by text: its Settings › To-do
  lists.

## 0.1.54 (2026-11-23)

- New: to-do lists for clients, through your Vibe Portal (needs Vibe Portal 0.5.0 or later).
  Send a client a list of documents to upload and questions to answer, from the client's
  **To-do lists…** button. The client answers on the portal: they upload a file, type an answer,
  or mark an item "does not apply".
- Every answer is recorded with its date and time, the person, their email and IP address, and,
  for a file, its SHA-256. Download the record as a PDF report, or file it into the client's
  folder.
- Files the client sends for an item arrive in the Portal inbox tagged with the item's document
  type, ready for Intake.
- Lists can remind the client by themselves every 3, 7 or 14 days, or with **Remind now**. Assign
  a staff member to be emailed when the client answers.
- **From last year's return…** reads the UltraTax return filed for the client and proposes an
  item for each W-2, 1099, K-1, 1098, interest and dividend payer, and more. Nothing leaves your
  PC until you send the list.
- **Admin › To-do templates**: save lists you send often and send one to many clients at once.
- A copy of each list is kept in the client's folder (`_Vibe/todo`), shown when the portal
  cannot be reached.
- To-do lists are off until an admin turns them on, in **Admin › Portal** here and in the
  portal's Settings.

## 0.1.53 (2026-11-23)

- New: an installer, `vibe-files-setup-x64.exe`. It asks whether to install for you only (no
  administrator rights needed) or for everyone on the PC (asks for an administrator), adds a
  Start menu entry and an entry in Settings › Apps to uninstall. Upgrades keep your choice.
- An installed copy keeps each Windows login's catalog and settings in
  `%LOCALAPPDATA%\Vibe Files\data`. Installing, upgrading and uninstalling never touch them or
  your cabinet.
- The portable zip is still available and works as before.
- Vibe Files has its own icon, in Explorer, the taskbar, the Start menu and the window.

## 0.1.52 (2026-11-23)

- Downloads move to this page, <https://github.com/KisaesDevLab/vibe-files-releases>. The
  update check in the app looks here.
- From this version Vibe Files is licensed under the VibeMyFirm Community License 1.0
  (LICENSE.md) instead of the GNU AGPL: free for your own entities' documents and records; work
  for paying clients needs a Pro License Key, which is not sold yet, so Kisaes permits it without
  a key in the 0.x test versions. The download includes `LICENSE.txt`, `NOTICE.txt` and
  `THIRD-PARTY-NOTICES.txt` for the components it contains.
- The footer shows the build identifier beside the version number. Please quote both when you
  report a problem.
- Security: a deliberately malformed PDF (thousands of nested arrays) could crash the app; it is
  now refused or read safely. The bundled SQLite and other components were updated for published
  security advisories.
- PDFs with an owner password (they open without one but restrict editing) are still refused by
  annotate, compress, flatten, OCR text layer, merge and split, as before. Filling forms still
  works on them.
- A client's date of birth given as only a year (for example 1990) is now reported as unreadable
  instead of being read as a 1905 date.

## 0.1.51 (2026-11-20)

- B2 sync is no longer tied to one computer. Whichever server holds the sync lease pushes and
  pulls the whole cabinet, and Admin › Devices names the one holding it.
- Copy and paste in Browse: Ctrl+C and Ctrl+V, or right-click › Copy and the Paste button.
  Files copied in Explorer can be pasted into a client folder.
