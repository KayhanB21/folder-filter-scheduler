# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0]

### Added
- **Test a rule before you save it.** Each rule card has a **Test** button
  next to **Run**. It checks the rule's folders without moving, tagging, or
  deleting mail. It reports how many messages match and lists sample subjects,
  senders, folders, and dates.
- **Last-run status on each rule card.** A card shows when the rule last ran
  and how many messages it matched, also when the card is collapsed. It shows a
  warning if the last run had errors. If a condition needs a permission that
  you haven't allowed, the card says that the condition can't match and shows
  a button that asks for the permission. **Test** shows the same warning next
  to its count.
- **Reorder, duplicate, and search rules.** **↑** and **↓** change the order
  that rules run in, **Duplicate** copies a rule, and **Filter rules…**
  searches a long list of rules.
- **Stop running later rules on matched messages.** With this option on, a
  later rule doesn't act on a message that matches the rule. Before a later
  rule acts on a message, the add-on checks it against each earlier rule that
  has the option on and watches the same folder. The check also runs when the
  later rule runs alone, through its own schedule or its **Run** button, and
  for mail that the earlier rule didn't scan in that run. If the add-on can't
  read a message to make the check, the later rule leaves the message alone
  and checks it again in the next run. **Test** doesn't make this check, so it
  counts such a message as a match.
- **Custom header conditions.** Choose **Custom header…** in a condition and
  enter a header name, such as `List-Unsubscribe`, `X-Spam-Status`, or
  `Return-Path`. The add-on downloads the message headers to read it, as it
  does for `Reply-To` and `List-Id`.
- **Message size and "to or cc" conditions.** A size condition matches mail
  larger or smaller than a number of KB or MB. A "to or cc" condition matches a
  recipient in `To` or `Cc`, including the address book and display-name
  checks. Neither condition downloads anything.
- **Remove tag and Clear all tags actions.** A rule can remove one tag or every
  tag from matched mail. A rule clears and removes tags before it adds tags or
  moves the message, so the order of the action rows doesn't matter.
- **Import of Thunderbird's own filters (`msgFilterRules.dat`).** **Import…**
  accepts a Thunderbird filter file as well as a JSON backup. It converts the
  supported conditions and actions, including **Stop execution**, and stages
  the rules for review. It skips a filter when a conversion would change which
  mail the filter matches or where that mail goes, or would drop an action
  from a filter that moves or deletes mail. It reports `is`, `isn't`,
  `begins with`, and `ends with` on `From`, `To`, and `Cc`, because Thunderbird
  compares them with each address and a condition here compares the whole
  header. It turns off a filter that Thunderbird runs only manually, after
  sending, or before archiving.
- **Right-click → "Create rule from this message…".** The command opens the
  options page with a draft rule filled in from the message's folder and its
  `List-Id`, `From`, or `Subject`. You choose an action and save.
- **Backups that work on another computer.** An export records the folder path
  and a hash of the account name for each folder. An import on another computer
  reconnects each folder in the same account. The backup doesn't contain
  account names.

### Changed
- **Shared reads and a 20-second read budget.** Rules in one run share each
  header and body read. Reads stop after 20 seconds of read time in one run.
  The next run continues after the last message checked, so a large folder
  finishes over several runs. This also holds for **Run** and **Run all rules
  now**: the timer continues their scan of the whole folder.
- **Narrower queries for rules that require all conditions.** Thunderbird
  filters by read status, star, and required tags before the add-on checks
  each message.
- **A text condition with a blank value never matches.** Every text contains
  the empty text, so `contains` with an empty value box matched every message,
  and a rule that matches any condition then acted on the whole folder. A
  regex that isn't valid never matches either, also when the condition is
  negated. **Save** names both cases. `is` with a blank value still means that
  the field is empty.
- **Run all rules now asks you to save first.** The run uses the saved rules,
  so the button refuses while a rule card has unsaved changes, as **Run** on
  one rule does.
- **An import skips a rule that loses an action.** When an action can't be
  imported and the rest of the rule still moves or deletes mail, the import
  skips the rule and says so. It reports a regex that isn't valid.
- **An import names the settings it replaces.** A JSON backup also holds the
  run interval, the Advanced settings, and the protected domains. The import
  replaced them without a message. It replaces only a setting that differs
  from the page, and the status lists each one, so you can check it before
  you save.
- **The diagnostics report hides rule names.** A rule made with **Create rule
  from this message…** is named after the sender or the subject, so a rule
  name can hold an address. Without **Include rule values**, the report shows
  each rule as its position and the first 8 characters of its id, and the log
  lines show the same id. It hides the folder in a log line about a failed
  scan too. This also holds for log lines written by an earlier version.
- **The diagnostics log shows where a run spends its time.** The line that
  ends a run gives the run time, the number of header and body reads, their
  total time, the slowest read, and how many reads got no answer or were
  skipped. The line of each rule gives its read time. A read that gets no
  answer names the account. A run of 30 seconds or longer is logged as a
  warning, also for a rule on its own schedule.

### Fixed
- **A header line named `Headers` doesn't hide the other headers.** A
  message with such a line read as if it had no other header, so a negated
  header condition could match it.
- **A scheduled scan covers all the mail from the last run on.** After a
  pause longer than the 30-day lookback, the scan started 30 days back and
  passed over the mail before that. This affected a rule on a monthly
  schedule, and any rule after Thunderbird was closed for more than 30 days.
- **A folder that no longer exists stays in the rule.** After a folder was
  deleted or renamed, the options page showed the first folder of the list as
  the destination of a move or copy action, and **Save** stored it. The page
  also dropped a missing source folder. Such a folder is listed under
  **Folders not found**, and **Save** keeps it until you choose another.
- **Every control on the options page has a name for screen readers.** 19
  controls had none, among them the field, operator, and value of a condition,
  the action list, and the **×** buttons.
- **Subfolders of a Trash folder are left out.** A rule that includes
  subfolders skipped a Trash folder nested under its folder, but scanned the
  folders inside that Trash.
- **A header read that fails with an error skips the message.** Only a timeout
  skipped it. After an error, the rule checked the message with blank headers,
  so a negated header condition could match mail it never read. The run also
  keeps the scan watermark, so the next run reads the message again.
- **A copy rule copies each message one time.** A copy leaves the original in
  the source folder, so later scans found the message and copied it again. Each
  rule remembers up to 50,000 copied messages for each destination folder, as
  hashed keys. Past that number, it checks the destination folder before each
  copy. If the add-on can't load these keys, it skips the rules that copy in
  that run.
- **Tag and mark actions run in groups of 25 and continue after a failed
  message.** They sent every update at the same time, and one failure stopped
  the action. A message whose update fails is left out of the rule's later
  actions, so a rule never moves it untagged. **Mark as not junk** also marks
  mail that has no junk status.

## [0.4.4]

### Fixed
- **A body condition checks the HTML part too** (#38). It read only the
  plain-text part when a message had one, and spam often puts other text there.
  It now checks every plain-text and HTML part, as Thunderbird's own body
  search does. A condition matches when any part matches, and a negated one
  only when no part does.

## [0.4.3]

### Added
- **Body condition** (#38). The `body` field checks the text of a message with
  `contains`, `is`, `starts with`, `ends with`, or `matches regex`, and can be
  negated. To read the text, the add-on downloads the whole message, so it
  reads the text only when the rule's other conditions can't decide. A
  message whose text doesn't arrive within 7 seconds is left out of the run
  and checked again on the next one. Line breaks count as spaces.

## [0.4.2]

### Added
- **The interface is ready for translation.** Every text on the settings page,
  the toolbar popup, the Add spam domains window, and the right-click menu
  comes from `_locales/<lang>/messages.json`. A language without a file, or a
  message a file leaves out, shows English. The diagnostics log and report
  stay English. `docs/TRANSLATING.md` explains how to add a language.
- **The interface in 7 more languages:** German, Spanish, French, Italian,
  Japanese, Korean, and Simplified Chinese. Thunderbird picks the language of
  its own interface. Thunderbird's own labels, such as the folder
  **Properties** checkbox in **Common problems**, use Thunderbird's wording
  for each language.

### Fixed
- **A rule that archives thousands of messages no longer stops the run.**
  Move, copy, archive, and delete hand Thunderbird at most 200 messages per
  call, one call after another. One archive of about 2600 messages finished
  but never answered, so the rules after it never ran until the next run.
  When an action needs more than one call, the diagnostics log records each
  one, such as `rule "Work": archive 400 of 2609`, so a call that stops
  answering shows where it stopped.

## [0.4.1]

### Added
- **Collapse accounts and folders in the folder list.** Click an account name
  to hide or show all of its folders. A folder with subfolders shows an arrow:
  click the arrow to hide or show its subfolders, and click the name to select
  the folder. A collapsed account or folder names how many selected folders it
  hides, and the filter box still searches every folder. Each one stays
  collapsed until you expand it, in every rule. **Expand** and **Collapse**
  under the **Folders** label open or close every account and folder at once.

- **The log counts SPF, DKIM, and DMARC results.** After the auth check line,
  a run with an authentication condition logs how many messages passed, didn't
  pass, or stayed unknown for each method, such as
  `dmarc 1 pass, 9 not pass, 0 unknown`. The log still names no sender or
  domain.

### Changed
- **An enabled rule needs a folder.** **Save** stops and names the rule when an
  enabled rule has no folder, because that rule scans nothing. A disabled rule
  still saves without folders.
- **Trusted authentication servers take one name per line.** The setting under
  **Advanced** is a text area like the domain list, so several servers are
  easier to read. A list saved with commas still works.

### Fixed
- **Code text in hints uses a monospace font.** The options page showed header
  names such as `Authentication-Results` and the example addresses in the hints
  in a serif font, because it had no font rule for that text.
- **Operators that don't fit the field sit under their own heading.** For the
  authentication, priority, and tag fields, Thunderbird drew the operators you
  can't choose in the normal text color, so they looked available. They now
  move to the end of the menu, under "Works with other fields".
- **The delete button stays on the condition row.** The operator list grew as
  wide as its longest label, which pushed the button onto the next line.

## [0.4.0]

### Added
- **SPF, DKIM, and DMARC conditions.** Choose the **authentication** field to
  check whether SPF, DKIM, or DMARC passes, or with **not**, whether it fails.
  SPF comes from the `Authentication-Results` header your provider adds. A
  sender can forge that header, so the add-on verifies DKIM signatures itself
  and works out DMARC from both. Only the topmost header counts, because your
  provider adds it last. To check, the add-on downloads each full message the
  condition looks at, once, and keeps the result for up to 90 days. For the
  DKIM key it asks a DNS server over HTTPS: Cloudflare or Google, which you
  allow the first time. If a check can't finish, the condition doesn't match,
  and the add-on tries again 3 times in the first minute, then every 30 minutes
  for 24 hours. Settings under **Advanced** turn the own check off, choose the
  DNS server, choose which result wins when the two disagree, and name the
  servers whose header you trust. The DKIM code comes from
  [DKIM Verifier](https://github.com/lieser/dkim_verifier) by Philippe Lieser,
  under the MIT license.

### Fixed
- **Regex conditions see the original case** (#28). The add-on lowercased the
  header text and the pattern before a regex ran, so a case-sensitive group
  such as `(?-i:[A-Z]+)` never matched upper-case text. Lowercasing the pattern
  also turned `\D`, `\S`, `\W`, and `\B` into `\d`, `\s`, `\w`, and `\b`. A regex
  still ignores case by default, so existing rules match the same mail.
- **Diagnostics times use your local time zone** (#28). The log and the report
  show times such as `2026-10-15 23:38:36 +02:00`, not UTC. The offset keeps a
  shared report exact.

## [0.3.6]

### Added
- **A schedule for each rule.** Turn on **Run this rule on its own schedule**
  on a rule card and enter a cron expression, such as `0 21 * * *` for 21:00
  every day. The smallest step is 1 minute. The card describes the expression
  in plain words, shows the next run time, and links to a cron editor. It is off
  by default. A rule with its own schedule runs only at those times: the timer
  and new mail no longer start it. A run that Thunderbird missed while it was
  closed happens at the next start. The diagnostics log records a run on a rule
  schedule only when it changes mail or fails, so a 1-minute schedule doesn't
  push older entries out. **Log every run on a rule's own schedule** under
  **Diagnostics** records them all. Import counts two rules that differ only by
  their schedule as different rules.
- **Read, star, junk, and tag conditions** (#14). A rule can check whether a
  message is read or unread, starred or not, junk or not, and whether it has
  one of your Thunderbird tags. None of them downloads anything. A scheduled
  run checks older mail only in the catch-up scan, so a rule can take up to 30
  minutes to act after you star, tag, or read an older message.
- **Priority condition** (#14). A rule can check whether the priority of a
  message is Highest, High, Normal, Low, or Lowest. To read it, the add-on
  downloads the headers of each message, so it is slower than the other
  conditions. A message with no priority counts as Normal. A message whose
  headers the add-on can't read never matches.
- **Three more actions** (#14): **Mark as unread**, **Remove star**, and
  **Mark as not junk**. The **Flag** action is now named **Add star**, as
  Thunderbird names it. Saved rules keep working.
- **`name shows a different address` condition.** It matches when the sender
  name contains an email address from a different domain than the real
  address, as in `"Lena <lena@yahoo.com>" <someone@sina.com>`. Spam does this
  to look like another sender. No rule uses the condition until you add it.
  Some mailing lists write names this way too, so try the rule with a move to
  a folder before you use Trash.
- **One right-click menu.** Right-click a message and select **Folder Filter
  Scheduler** for three entries: **Add spam domains**, **Run all rules now**,
  and **Run a rule**, which lists your rules so that you can run one. To hide
  the menu, clear **Show Folder Filter Scheduler in the right-click menu**
  under **Advanced**.
- **Short name.** **Use the short name FFS** under **Advanced** shows FFS on
  the toolbar button and as the name of the right-click menu. It is off by
  default.
- **Toolbar button.** It opens a small panel with **Run all rules now**, one
  button for each rule, and **Open settings**. To remove the button, use
  Thunderbird's toolbar customization.
- **Greyed-out choices on a condition row.** The field and operator lists show
  every choice. A choice that doesn't work with the rest of the row is greyed
  out, and hovering over it says why. For example, **reply-to or from** works
  only with **domain is in list**, and **older than** works only with the
  `age` field. Before, the lists hid those choices.
- **Run button on each rule.** It runs only that rule, on every message in its
  folders, and leaves the other rules alone. The button runs the saved rule, so
  it asks you to save first when the card has changes.
- **Common problems** section on the options page and in the README. It
  explains why a rule can miss mail in an IMAP folder other than the Inbox, and
  which Thunderbird folder setting fixes it (#12).

### Fixed
- **New mail delayed scheduled runs** (#12). Each new message woke the add-on,
  which restarted the 10-minute timer, so steady mail pushed the scheduled run
  back again and again. The add-on now keeps a running timer and re-creates it
  only when the interval changes.
- **A header download that never answers no longer blocks a run** (#15). A
  rule that reads Reply-To, List-Id, or Sender downloads the headers of each
  message. Each download now has a 7-second limit. Thunderbird has a second,
  slower way to read headers, which reads the whole message. When the first
  way passes the limit, the add-on reads that message the second way and keeps
  to it on that account until Thunderbird restarts, so later runs skip the
  wait. So a rule on Reply-To works again on an account where the first way
  never answers. After 2 reads
  end with no answer from either way, the run stops downloading and leaves the
  remaining messages for the next run. The right-click **Add spam domains**
  entry reads headers the same way.
- **Diagnostics log shows when a run starts** (#15), so a run that Thunderbird
  suspends partway leaves a trace.
- **An address inside the sender name hid the real sender.** For a sender such
  as `"Lena <lena@yahoo.com>" <someone@sina.com>`, the add-on read
  `yahoo.com`, the address in the name. So a domain list with `sina.com`
  missed the message, **Add spam domains** offered nothing because
  `yahoo.com` is protected, and an address-book check compared the wrong
  address. All three now read the real address, `someone@sina.com`.

## [0.3.5]

### Added
- **Include subfolders.** A rule can scan every folder under the ones you
  picked, worked out on each run so new subfolders are covered. A Trash folder
  and any folder the rule moves or copies into are skipped, so a rule never
  deletes mail from Trash for good or scans its own output again. New mail in a
  subfolder triggers the rule too.
- **Folder filter.** A search box above each rule's folder list narrows it to
  matching paths, and *Select all matching* picks every match. Selections made
  earlier are kept while you filter, and a count shows how many the filter hides.
- **Theme switch.** A sun, moon, and monitor switch in the header picks Light,
  Dark, or System. System, the default, follows Thunderbird's theme.

### Changed
- **The folder list is a tree.** Folders are grouped by account with a line
  between accounts, indented under their parent, and joined by dashed guide
  lines. While a filter is active, each
  match shows its full path. With *Include subfolders* on, the list marks every
  folder the rule scans without you picking it.

## [0.3.4]

### Added
- **Archive action.** Archives matched mail the way Thunderbird's Archive
  button does, so each message follows its own account's archive settings,
  including yearly or monthly subfolders. An account with archiving turned off
  keeps its mail in place. Like Move and Trash, Archive ends the rule, so a tag
  action in the same rule runs first.

## [0.3.3]

### Changed
- **No action is pre-selected any more.** New rules and "+ Add action" used to
  start on "Move to Trash", so adding a tag action and missing the row above it
  sent the mail you meant to tag to Trash. A new action row now starts on
  "Choose an action…", and Save is refused, with the rule named, until every
  row has a real action.

### Added
- **To and Cc in address-book conditions.** The condition matches when any
  recipient is in the chosen book.

## [0.3.2]

### Added
- **Tag action**: apply one of your Thunderbird tags to matched mail. Tags
  already on a message are preserved, since `messages.update` replaces the whole
  tag array, so several rules can tag the same message. Listing your tags for
  the picker needs the `messagesTagsList` permission, which is optional and
  requested from the options page only when you add a tag action; applying a tag
  does not need it, so a rule keeps working if the permission is later revoked.
- **Several actions per rule.** "If from is in address book Friends, tag as
  Friends and move to the Friends folder" is now one rule instead of two.
- **Runs on new mail**, alongside the timer, as suggested by the Thunderbird
  reviewer. `messages.onNewMailReceived` is registered with `monitorAllFolders`,
  since the folders this add-on exists for are the ones that are not the Inbox.
  Arrivals arm a debounce (10s by default), so one mail sync produces one run,
  and the run is scoped to the rules watching the folders that received mail.
  Needs no new permission: `accountsRead` and `messagesRead` are already held.
- **A re-entrancy gate** (`src/runner.js`) in front of every run. Two runs can
  no longer overlap and corrupt the per-rule run state, triggers arriving during
  a run collapse into a single follow-up, and a manual "Run all rules now" is
  never answered by an incremental pass that happened to be underway.
- **Advanced settings** at the bottom of the options page: the new-mail trigger
  and its delay, the catch-up interval and lookback, and the scan overlap. What
  were constants in `scan.js` are now configurable, clamped in `src/settings.js`
  so no value can make every run a full folder scan. They travel with rule
  export and import.

### Changed
- A rule stores `actions` (a list) instead of `action`. Existing rules are
  migrated on first load and older export files still import.
- Execution order is derived, not stored: the action that consumes the message
  (move, Trash, delete permanently) always runs last, and at most one such action
  is allowed per rule. A move invalidates the message ids, so "move then tag"
  would otherwise tag nothing.

### Fixed
- Dark mode. The options and confirmation pages already followed Thunderbird's
  theme through `color-scheme` and the system colours, but the two fixed accents
  did not: the danger red (`#d70022`) and the accent blue used as text were both
  close to unreadable on a dark background. Each now has a dark variant, and the
  accent is split into a button-background colour and a text colour, which need
  contrast in opposite directions.

## [0.3.1]

### Added
- **Address-book conditions**: `from` / `reply-to` / `sender` · `is in address
  book` · a chosen book or all local books, negatable. Books are loaded once per
  run into a set, so each message is a single lookup. A book that cannot be
  read, is empty, or no longer exists never matches in either polarity, nor does
  a message with no usable sender address; with "all books", one unreadable book
  makes the whole condition inert. LDAP books are skipped since they cannot be
  enumerated. The `addressBooks` permission is optional and requested from the
  options page only when this condition is used, so existing users see no update
  prompt.
- **Diagnostics**: a persistent log of the last 1000 engine events and a
  plain-text report (copy or save) on the options page, including Thunderbird
  version, interval, next alarm, each rule's shape and run state, and the log.
  Condition values, domain lists and folder ids are redacted unless the user
  opts in.

### Changed
- Every run now logs one line per rule: scan kind, date range, messages scanned,
  matched and actioned, duration, and whether errors occurred.

## [0.3.0]

### Added
- **Age conditions**: `age` · `older than` / `newer than` · N days. Lets a rule
  express "move mail to Archive after 30 days" or "mark anything older than a
  week as read", which the built-in retention policy cannot, since it only
  deletes. Age is measured from the `Date` header, as Thunderbird's own "Age in
  Days" filter does. A condition with a blank or zero day count never matches.
  Requested in [#2](https://github.com/KayhanB21/folder-filter-scheduler/issues/2).

### Changed
- Rules with an age condition are not scanned incrementally, since the messages
  they target are by definition old. An `all` rule with `older than N` is
  queried with an upper Date bound instead, so only the old tail of the folder
  is read.

## [0.2.1]

### Fixed
- Scheduled runs could permanently miss mail whose `Date` header sits hours
  behind its real arrival time. Incremental scans filter on that header, which
  the sender controls, so such a message never fell inside the window and was
  only ever caught by a manual run. Scheduled runs now do a wider catch-up scan
  (the last 30 days of the folder) on the first pass and then every 30 minutes,
  bounding the worst case to half an hour. **Run all rules now** is unchanged
  and still scans everything. Reported against a Hotmail Junk folder where
  spam arrived with a `Date` seven hours old.

## [0.2.0]

### Added
- **Add spam domains to Folder Filter Scheduler**: a message-list context-menu
  action that extracts sender domains from the selected messages and merges them
  into a standing block rule. Domains are harvested from both `Reply-To` and
  `From` and presented in separate groups, since most spam carries only one of
  the two and a `From` domain is forgeable enough to warrant its own review.
  Well-known provider domains are never blocked, and a confirmation dialog (with
  a "don't show this again" opt-out) lists exactly what will be added before
  anything is written.
- Conditions may watch several headers at once via `fields`, so one domain list
  can cover `reply-to` and `from` together.
- Collapsible rule cards with a one-line summary, plus **Collapse all**. Stored
  in `localStorage` as a view preference only, never in the saved config, and
  rules default to collapsed on a first visit with more than three of them.
- Content hashing of rules (`ruleFingerprint` / `ruleHash`). Importing a rule
  that already exists skips it and names the rule it duplicates, so re-importing
  the same file is a no-op. The hash covers folders, conditions, and action but
  ignores name and enabled state, so renaming a rule does not change it.
- Import and export of rule sets as JSON (`src/rules.js`). Exports are named with
  the local date and time (`ffs-rules-YYYY-MM-DD-HHMM.json`) so successive backups
  sort chronologically rather than overwriting each other, and the file records an `exportedAt` timestamp. Imported rules are
  rebuilt field by field from known-good values, so an unknown action, an empty
  domain list, an empty operator value, or a folder absent from this profile is
  dropped and reported instead of stored. Nothing is written until Save.
- New `domainInList` condition operator, holding a whole domain list in one
  editable box and matching subdomains automatically. An empty list never
  matches, so a blank block list cannot affect a folder.
- Editable protected-domains list on the options page, seeded with the major
  freemail providers.
- Stable per-rule ids, so run state survives renaming a rule.
- `src/domains.js`: pure, unit-tested domain extraction, validation, and list
  matching, following the same no-extension-APIs rule as `matcher.js`.

### Changed
- Scheduled runs are now incremental, examining only messages that arrived since
  the previous run (with an overlap for clock skew and mildly backdated mail).
  **Run all rules now** still scans folders in full, and is the escape hatch for
  backlog or forged `Date` headers.
- Header reads use `messages.getHeaders()` instead of `messages.getFull()`,
  skipping MIME parsing.
- Minimum supported Thunderbird raised from 128 to **147**. ESR 140 reached end
  of life in August 2026.

## [0.1.1]

First public release on addons.thunderbird.net. (0.1.0 was uploaded then deleted
before review, so AMO retired that version number.)

### Added
- Self-contained rule engine: conditions (`from`, `to`, `cc`, `subject`,
  `reply-to`, `list-id`, `sender`) with `contains` / `is` / `starts with` /
  `ends with` / `matches regex`, each optionally negated, combined with AND/OR.
- Actions: move to Trash, move/copy to a chosen folder, mark read/flagged/junk,
  delete permanently.
- Periodic execution on **any** folder via the `alarms` API, plus a manual
  "Run all rules now" button.
- Cross-account moves: "Move to folder…" can target a folder in a different
  account (e.g. Yahoo Bulk → Outlook Trash).
- Modular action registry (`src/actions.js`) as the single source of truth for
  both the engine and the options UI, with unit tests.
- Lazy full-message fetch: rules using only cheap indexed headers
  (`from`/`to`/`cc`/`subject`) download nothing.
- Options page for managing rules, source folders, and the interval.
- Localization for English, German, French, Spanish, Italian, Japanese,
  Simplified Chinese, and Korean.
- Unit tests for the matcher and a GitHub Actions CI pipeline.
