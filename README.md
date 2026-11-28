# Folder Filter Scheduler

A Thunderbird [MailExtension](https://webextension-api.thunderbird.net/) that runs
message-filter rules on **any folder, on a schedule** — the piece stock Thunderbird
only does for the Inbox.

[![CI](https://github.com/KayhanB21/folder-filter-scheduler/actions/workflows/ci.yml/badge.svg)](https://github.com/KayhanB21/folder-filter-scheduler/actions/workflows/ci.yml)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://www.mozilla.org/MPL/2.0/)

![The options page: a rule matching mail from an address book, tagging it and moving it to a folder, with two more rules collapsed to one-line summaries](docs/images/04-options-page.png)

## The gap this fills

Thunderbird's message filters can only run **automatically** on the Inbox. The
"Periodically, every N minutes" and "Getting New Mail" triggers never touch other
folders — so mail a provider files **server-side** into Junk/Bulk (where Inbox
filters never see it) can't be auto-processed by a filter at all.

The one add-on that solved this, **Auto Filter Timer**, was last updated in **2018**
and is a legacy overlay extension — it cannot load on any modern Thunderbird. There
is a standing [Mozilla Connect feature request](https://connect.mozilla.org/t5/ideas/thunderbird-please-add-possibility-to-run-message-filters/idi-p/53705)
asking for native non-Inbox filter scheduling. This project is the modern,
WebExtension-era replacement.

## A deliberate design decision (and the constraint behind it)

You might expect this add-on to simply *re-run your existing Thunderbird filters* on
another folder. **It can't** — and neither can any modern add-on. The MailExtension
API exposes no hook to invoke Thunderbird's built-in message-filter engine on demand.

So instead of pretending, this add-on ships its **own** rule engine: it reimplements
condition matching ([`src/matcher.js`](src/matcher.js)) and the actions
([`src/background.js`](src/background.js)), and drives them from the `alarms` API.
The matcher is a pure, dependency-free module so the matching logic is unit-tested
under plain Node, with no Thunderbird needed — see [`test/matcher.test.js`](test/matcher.test.js).

## Features

- **Conditions** on `from`, `to`, `cc`, `to or cc`, `subject`, `body`, `reply-to`, `list-id`, `sender`,
  or any **custom header** (`List-Unsubscribe`, `X-Spam-Status`, `Return-Path`, …)
  with `contains` / `is` / `starts with` / `ends with` / `matches regex`, each
  optionally negated, combined with AND or OR.
- **Age and size conditions**: `age` · `older than` / `newer than` · N days,
  and `size` · `larger than` / `smaller than` · N `KB` or `MB`. Both read
  Thunderbird's indexed header with zero downloads, unlocking rules like
  "archive mail over 5 MB after 90 days".
- **Address-book conditions**: `from` / `reply-to` / `sender` / `to` / `cc` / `to or cc` · `is in address
  book` · one book or all of them, negatable. "Move mail from people I don't know
  out of this folder" becomes one condition. Access to address books is an
  optional permission, asked for only when you use it.
- **Authentication conditions**: `authentication` · `passes` · SPF, DKIM, or
  DMARC, negatable. "Move mail that fails DKIM out of this folder" becomes one
  condition. SPF comes from the `Authentication-Results` header your provider
  adds. The add-on verifies DKIM itself, because a sender can forge that header,
  and works out DMARC from both. The check downloads each full message once and
  asks a DNS server over HTTPS (Cloudflare or Google) for the signing key, after
  you allow it. Results are cached. The DKIM code comes from
  [DKIM Verifier](https://github.com/lieser/dkim_verifier) (MIT license).
- **Diagnostics**: a report you can copy or save from the options page, with
  your Thunderbird version, the shape of each rule, and what recent runs did.
  Addresses, domains, patterns, folder names and rule names are left out unless
  you opt in.
- **Actions**: move to Trash, archive with each account's own archive
  settings, move/copy to a chosen folder (**including a folder
  in a different account**, for example Yahoo Bulk → Outlook Trash), add, remove, or
  clear Thunderbird tags, mark read or unread, add or remove a star, mark junk
  or not junk, or delete permanently. Actions
  live in a single [registry](src/actions.js) that drives both the engine and
  the UI, so adding one is a one-entry change.
- **Several actions per rule**: "tag as Friends *and* move to the Friends
  folder" is one rule. The action that consumes the message (move, archive,
  Trash, delete) always runs last, whatever order you put the rows in, because a move
  invalidates the message ids that the other actions need. For the same reason a
  rule may carry only one of those.
- **Multiple source folders per rule**, spanning multiple accounts — one rule can
  watch Yahoo Bulk *and* Outlook Junk at once, and "Move to Trash" routes each
  match to its own account's Trash.
- **Folder picker built for deep trees.** Folders are grouped by account and
  drawn as a tree with dashed guide lines. Type in the filter box to narrow the
  list to matching paths, then press *Select all matching* to pick every one.
  Folders you picked earlier stay picked while you filter.
- **Include subfolders.** Tick it and a rule also scans every folder under the
  ones you picked, including folders you create later. The picker marks those
  folders as included. Two kinds are skipped: a Trash folder, because trashing
  mail already in Trash deletes it for good, and a folder the rule moves or
  copies into, because the rule would scan its own output again.
- **Light or dark.** The options page follows Thunderbird's theme, or you can
  pick Light or Dark with the sun and moon switch in the header.
- **Any folder, on a timer** — not just the Inbox.
- **Runs on new mail too.** Thunderbird reports each arrival through
  `messages.onNewMailReceived`, so a rule fires seconds after mail lands instead
  of waiting out the interval. Arrivals are debounced, so one mail sync causes
  one run, and only the rules watching the folders that got mail are checked.
  The timer stays as the backstop, and the trigger can be turned off under
  **Advanced**.
- **Advanced settings** at the bottom of the options page: the new-mail trigger
  and its debounce, the catch-up interval and lookback, and the incremental scan
  overlap. Every value is clamped to a safe range on save.
- **Lazy fetching & query pushdown**: a rule that only uses
  `from`/`to`/`cc`/`to or cc`/`subject`/`age`/`size`/`read`/`star`/`junk`/`tag`
  reads the free indexed header and downloads nothing; `all` (AND) rules push
  `read`, `star`, and positive `tag` conditions down into `messages.query()`.
  Header and body reads are cached per run across rules and capped to a
  20-second run budget so slow IMAP folders never hang an event page.
- **Right-click actions**: select spam in any folder, choose *Folder Filter
  Scheduler*, then *Add spam domains* to merge sender domains into a standing
  block rule, or choose *Create rule from this message…* to open the options
  page with a draft rule pre-filled from that message's folder and `List-Id` /
  `From` / `Subject`. Well-known providers (gmail, yahoo, outlook, …) are never
  blocked.
- **Run from the menu or the toolbar**: the same right-click menu has *Run all
  rules now* and *Run a rule*, which lists your rules. The toolbar button opens
  a panel with the same choices. To remove the button, right-click the toolbar,
  select **Customize**, and drag the button off. To hide the right-click menu,
  clear *Show Folder Filter Scheduler in the right-click menu* under
  **Advanced**. *Use the short name FFS*, also under **Advanced**, shows FFS
  in both places.
- **Import / export rules**: export portable JSON backups (recording a hash of each
  account name and the folder paths alongside folder IDs so folders reconnect automatically
  on another computer), or import Thunderbird's built-in `msgFilterRules.dat`
  directly. Imported rules are validated field by field and staged on the page
  for review before anything is stored.
- **Domain-list conditions** that match subdomains automatically (`evil.com` also
  catches `bounce.evil.com`) and hold hundreds of entries in a single editable box.
- **Incremental scheduled scans**: a scheduled run only examines messages that
  arrived since the last one, so a per-message header read stays affordable. A
  wider catch-up scan every 30 minutes picks up mail whose `Date` header lags
  its real arrival. **Run all rules now** always scans the whole folder.
- **Test Rule (Dry Run) preview**: click **Test** on any rule card, even before
  saving, to see how many messages would match and inspect matched subjects,
  senders, and folders without moving, tagging, or deleting a single email.
- **Per-rule status at a glance**: each card displays when it last ran and how
  many messages matched (even when collapsed), plus an inline warning if the
  last run had errors. If a condition needs a permission that you haven't
  allowed, the card says that the condition can't match and shows a button that
  asks for the permission.
- **Rule management at scale**: reorder rules top-to-bottom with **↑ / ↓**,
  clone rules in one click with **Duplicate**, filter large rule sets with the
  **Filter rules…** search bar, and tick **Stop running later rules on matched
  messages** to keep later rules from acting on mail that an earlier rule
  matches (this also holds for single-rule **Run** and for independent
  per-rule cron schedules; also mapped automatically when importing
  Thunderbird's `Stop execution` filter action).
- **Run now** button for immediate, on-demand runs, and a **Run** button on each
  rule that runs only that rule.
- **A schedule for each rule**, written as a cron expression such as
  `0 21 * * *`, to the minute. It is off by default. The options page describes
  the expression in plain words and shows the next run time.

## Install (temporary / development)

1. Clone this repo.
2. In Thunderbird: **Tools → Developer Tools → Debug Add-ons**.
3. **Load Temporary Add-on…** and pick `manifest.json`.

A signed `.xpi` for permanent install will follow once published to
[addons.thunderbird.net](https://addons.thunderbird.net).

## Using it

### 1. Open the options page

Open the Thunderbird menu (☰, top-right):

![Thunderbird menu button](docs/images/01-open-menu.png)

Choose **Add-ons and Themes**:

![Add-ons and Themes in the menu](docs/images/02-addons-and-themes.png)

Find **Folder Filter Scheduler** and click the **wrench / options** button:

![Folder Filter Scheduler options button](docs/images/03-extension-options.png)

### 2. Create a rule

![Configuring a rule on the options page](docs/images/04-options-page.png)

- **Run every** — how often the schedule fires (in minutes).
- **Folders** — pick one or more source folders (Cmd-click to multi-select). They
  can span multiple accounts.
- **Match** — `any` (OR) or `all` (AND) of the conditions below.
- **Condition** — e.g. `reply-to` · `contains` · a value. Tick **not** to negate.
  Choosing the `age` field swaps the row to `older than` / `newer than` and a
  number of days. Choosing `is in address book` swaps the value for a book picker;
  the first time, it shows **Allow address book access…** instead.
  The `read`, `star`, and `junk` fields check the state of a message, with
  choices such as `is unread` or `is not starred`. The `tag` field checks for
  one of your Thunderbird tags; tick **not** for "does not have the tag". None
  of the four downloads anything. A scheduled run checks older mail only in the
  catch-up scan, so after you star, tag, or read an older message, a rule can
  take up to 30 minutes to act on it. **Run** checks every message at once.
  The `priority` field checks for Highest, High, Normal, Low, or Lowest. To
  read it, the add-on downloads the headers of each message, so it is slower
  than the other fields. A message with no priority counts as Normal.
  The `body` field checks the text of the message with the same choices as
  `subject`. To read it, the add-on downloads the whole message, so it is the
  slowest field. It reads the text only when the rule's other conditions can't
  decide. It checks both the plain-text part and the HTML part, turned into
  text, as Thunderbird's own body search does. Line breaks count as spaces, so a phrase
  matches when the sender wraps it across two lines.
  Choosing `name shows a different address` needs no value. It matches when the
  sender name contains an email address from a different domain than the real
  address, as in `"Lena <lena@yahoo.com>" <someone@sina.com>`. Spam does this
  to look like another sender. Some mailing lists do it too, so try the rule
  with a move to a folder before you use Trash.
- **Then** — one or more actions, e.g. *Tag as… Friends* followed by *Move to
  folder…*. The hint line under each explains exactly what it does. **+ Add
  action** adds another; the action that moves or deletes always runs last, so
  the others still see the message. A new action starts on *Choose an action…*
  and the rule cannot be saved until you pick one, so nothing is trashed by
  default. On `to` and `cc`, an address-book condition matches when any
  recipient is in the book; your own address is usually one of them.

### Advanced settings

![The Advanced section: the new-mail trigger and the scan timings](docs/images/07-advanced-settings.png)

At the bottom of the options page. The defaults suit most people:

- **Also run when new mail arrives** — on by default. Without it, rules only run
  on the timer, so new mail waits up to that long.
- **Wait N seconds** — one mail sync reports many messages; waiting collapses the
  batch into a single run. Capped at 15 seconds, because Thunderbird suspends an
  idle add-on after about 30.
- **Catch-up scan** — how often, and how far back, the wider pass runs that
  catches mail whose `Date` header lags its real arrival.
- **Overlap** — how far before the previous run each normal scan starts.

### 3. Or build a block list by right-clicking

Select one or more spam messages, right-click, and choose **Folder Filter
Scheduler**, then **Add spam domains**. The add-on reads each message's `Reply-To` and `From`
headers, extracts the sender domains, drops anything on the protected-domains
list, and shows you what it found. Confirm, and the domains are merged into a rule
named **Spam domains** that moves matches to Trash on the normal schedule.

Two things worth knowing:

- The dialog groups domains by the header they came from. `Reply-To` is harder to
  forge on bulk mail, but plenty of spam carries none at all, so `From` is
  harvested too and shown separately: a `From` domain can be forged to impersonate
  a real company, so uncheck anything you do not recognise before adding.
- The protected-domains list (editable on the options page) means this will not
  block mail from gmail, yahoo, outlook and similar. That is deliberate: blocking
  a whole provider would discard far more legitimate mail than spam.

### Backing up and moving rules

**Export…** writes the current rules, protected-domains list, interval, and
portable folder paths (`folderRefs`) to a JSON file named with the local date
and time (`ffs-rules-2026-08-24-2013.json`), so successive backups sit side by
side in chronological order instead of overwriting each other. **Import…**
accepts both Folder Filter Scheduler `.json` exports (automatically reconnecting
folders when moved to another computer) and Thunderbird's built-in
`msgFilterRules.dat` filter files. Every imported rule is validated field by
field and staged on the page for review; nothing is stored until you press
**Save**. Anything unsupported or unrecognised is dropped and reported rather
than imported. A rule is skipped whole, and reported, when dropping a part
would make it match more mail or move or delete mail without one of its
actions.

Each rule carries a short **hash** of what it does — its folders, conditions, and
actions, ignoring its name. Importing a rule whose hash already exists skips it and
says which rule it duplicates, so re-importing the same file is a no-op instead of
a way to accumulate copies. Renaming a rule does not change its hash.

Rules can also be **collapsed** to a one-line summary, individually or with
**Collapse all**. That is a view preference stored in the browser only: it never
changes what is saved or exported.

Click **Save**, then **Run all rules now** to test immediately. To test one
rule, click **Run** on its card: it scans every message in that rule's folders
and leaves the other rules alone. Either way, the status line reports how many
messages were affected.

> **Speed of `Reply-To` rules.** A rule matching a non-indexed header reads the
> headers of each candidate message. Scheduled runs are incremental, so in steady
> state that is only the newly arrived mail; the periodic catch-up scan (every 30
> minutes, last 30 days) and every manual run cover more. Enabling offline
> storage for the folder makes this local and much faster.

> **Age conditions and scanning.** Age is measured from the message's `Date`
> header, the same value Thunderbird's own "Age in Days" filter and folder
> retention policy use. A rule with an age condition cannot be scanned
> incrementally (a message that turns 30 days old today arrived 30 days ago), so
> such rules always look at the whole folder. When the rule uses **all** with
> `older than N`, only the part of the folder older than N days is queried, which
> is the part a move action drains, so steady state stays cheap.

> **Address-book conditions and safety.** Books are read once per run. A
> condition whose book cannot be read, is empty, or was deleted **never matches**,
> negated or not, and so does a message with no usable sender address. That is
> what keeps "From is not in my address book → Trash" from emptying a folder
> when a book fails to load. With "All address books", one unreadable book makes
> the whole condition inert rather than treating its contacts as strangers.
> Remote (LDAP) books cannot be enumerated and are skipped.

> **Header matching and offline storage.** Conditions on `from`/`to`/`cc`/`subject`
> read the indexed header and need no download. Conditions on `reply-to` (or other
> non-indexed headers) require the full message: on an online IMAP folder it is
> fetched on demand, so it works either way. For speed and offline use, enable
> offline storage for the folder (Account Settings → Synchronization & Storage) and
> run **Repair Folder** once.

## Give a rule its own schedule

By default every rule runs on the timer at the top of the options page, and when
new mail arrives. To run one rule at set times instead, turn on **Run this rule
on its own schedule** on its card and enter a cron expression.

A cron expression has five fields: minute, hour, day of month, month, and day of
week. Times are your computer's local time. The table shows some examples.

| Expression | When the rule runs |
| --- | --- |
| `0 21 * * *` | At 21:00 every day |
| `*/5 * * * *` | Every 5 minutes |
| `0 9 * * mon-fri` | At 09:00 on Monday through Friday |
| `30 8 1 * *` | At 08:30 on day 1 of the month |

The card shows the expression in plain words and the next run time, and links to
[crontab.guru](https://crontab.guru/), an editor that explains each field.

A rule with its own schedule runs only at those times. The timer and new mail
don't start it. The **Run** button on the card and **Run all rules now** still
do. If Thunderbird is closed at a scheduled time, the rule runs one time when
Thunderbird next starts.

The diagnostics log records a run on a rule's own schedule only when it changes
mail or fails. To record every such run, turn on **Log every run on a rule's own
schedule** under **Diagnostics**.

## Common problems

**A rule misses mail in Sent or another folder that isn't the Inbox.** For IMAP
accounts, Thunderbird checks only the Inbox for new mail by default. The add-on
can process only messages that Thunderbird has downloaded, so mail that another
program sends through your account, or that a server rule files, waits until you
open the folder. **Run all rules now** seems to work because you opened the folder
first. To fix this, right-click the folder and open **Properties**. On the
**General** tab, turn on **When getting new messages for this account, always
check this folder** (#12).

**Mail arrived while Thunderbird was closed.** Rules run only while Thunderbird
is running. After Thunderbird starts, the first scheduled run checks the
catch-up window (30 days by default) and processes anything it missed.

The options page has the same list under **Common problems**.

## Reporting a problem

Open the options page, expand **Diagnostics** at the bottom, and press **Copy
report** or **Save report…**. Paste it into your email or a
[GitHub issue](https://github.com/KayhanB21/folder-filter-scheduler/issues). The
report shows every scheduled and manual run of the last few hours: which scan
ran, over what date range, how many messages were scanned and matched, and any
errors. It also shows how long each run took, how much of that time went to
header and body reads, and which account gave no answer to a read. It is plain
text and shown in full before you send it.

## Develop

```bash
npm test     # run the matcher unit tests (Node's built-in test runner)
npm run lint # syntax-check the sources
```

No dependencies — Node 18+ only. The matcher is intentionally isolated from the
extension APIs precisely so it stays this easy to test.

## Compatibility

Targets Thunderbird **147+**. Version 0.1.x supported 128+; 0.2.0 raised the floor
to use `messages.getHeaders()` (TB 147+), which skips the MIME parsing that
`getFull()` does for the header-only reads a `Reply-To` rule performs. The add-on
still calls `getFull()` if `getHeaders()` is missing, so 147 is a support
decision more than a technical one. ESR 140 reached end of life in August 2026,
so supported installations are on 153 or newer.

## Privacy

The add-on collects and transmits nothing — all processing is local. See
[PRIVACY.md](PRIVACY.md).

## License

[MPL-2.0](LICENSE) — the same license Thunderbird itself uses.
