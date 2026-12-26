---
name: saizeriya-cli-muse
description: Operate the saizeriya.js CLI as Muse on behalf of the user at their own Saizeriya table. Use when the user sends a table QR photo or URL and wants an AI agent to start or resume a mobile-ordering session, look up the item codes they name, manage the cart, read order-history details, or submit the exact order they approved.
---

# Saizeriya CLI (Muse)

Unofficial client (`pnsk-lab/saizeriya`, npm package `saizeriya.js`, binary
`saizeriya`). Not endorsed by Saizeriya. Use it only for the table session
the user is physically at and handed over themselves, and fall back to the
official mobile-order web page in the browser if the CLI fails or its
output does not match the table state.

## Get the session from the QR

- A table QR photo decodes to an `ioes*.saizeriya.co.jp/saizeriya3/` URL.
  Decode it locally (for example a small jsQR script over a crop of the QR
  region, or `npx -y qr-scanner-cli <photo> --clear`). Never upload the
  photo or the decoded URL to a third-party decoder.
- The decoded URL is a live table session token. Pass it only to the CLI
  command the user asked for; never print it back, or put it in memory, a
  skill, a commit, or a message to anyone else.
- Confirm the table number from the photo/session display before ordering.
- The saved session snapshot (`~/.saizeriya-cli/sessions.json`) contains
  the QR URL and cookies; treat that file as a secret and remove the
  session (`rm <name>`) once the meal/checkout is done.

## Commands

```bash
npx -y saizeriya.js help
npx -y saizeriya.js start <name> <qrurl> [--people <count>]
npx -y saizeriya.js use <name>
npx -y saizeriya.js list
npx -y saizeriya.js rm <name>
```

`start`/`use` open a REPL; send one command at a time over stdin. Piping
all commands at once loses lines after the first (readline closes on EOF),
so feed them with delays, e.g.
`{ echo state; sleep 2; echo exit; } | npx -y saizeriya.js use <name>`.
`start` without `--people` picks up the party size already set on the
table session. The npm build may lag this repo, so trust `help` output.

- Read-only: `state`, `cart`, `lookup <code>`, `check order`,
  `check last`, `check midnight`, `help`, `exit`
- Reversible cart changes, only within the user's stated order:
  `add <code> [count] [--mod-id <id>] [--mod-count <count>] [--reorder]`,
  `remove <index>`, `menu`, `cart-page`, `history`, `reorder <code>`
- Approval-required, explicit user approval immediately before running:
  `people <count>`, `submit`, `account`, `receipt`, `call staff`,
  `call dessert`, `alcohol`

`people` can lock the party size, `submit` sends the cart to the kitchen,
`account` enters checkout, and `receipt` finalizes checkout and shows
cashier-barcode instructions. None of these is read-only or idempotent.
The CLI `receipt` command prints the account lines and total, then
`barcode: <value>` and `barcode-image: <src>` when the receipt page
carries them; show that barcode to the user only at actual checkout.

## Order-history details

`history` prints the submitted-order rows (name, count, price), the item
count and tax-included total, then the state line. This uses `getHistory()`
in both the fetch and browser clients: the same `proc=history` POST as
`goToHistory()`, with the rows parsed by `getAccountSummary()`. The
history fetch can take around ten seconds, so feed the REPL `exit` well
after `history`. Item names in this markup can be shorter half-width forms
of the browser names.

The official page shows the same details: from the menu-number entry
screen, bottom navigation 「注文履歴」 opens the history page (columns
品名/数量/価格, a 「再注文」 button per row, count and total, and a note
that orders may take a few minutes to appear; no table number there).
Bottom navigation is 「注文追加」「注文かご」「注文履歴」「店員呼出」
「会計伝票」; 「注文追加」 returns to number entry. Do not run `account`
just to read history, and never `receipt` for reading.

## Ordering rules

- Ask for the party size and the exact items (menu code or name, quantity)
  when the user has not given them. Do not invent codes, quantities,
  modifiers, or a QR URL.
- Look up only codes the user named or that appear on the menu they are
  looking at. Never enumerate or brute-force menu IDs against the service.
- Before `submit`, verify item name, quantity, unit price, and cart total,
  and that no extra items are in the cart. If the displayed name does not
  match the code the user gave, stop and report it instead of submitting.
- The user's instruction naming the exact item and quantity is the
  approval to submit that item; anything beyond it needs a new approval.
- After `submit`, confirm from the completion output, `check order`, and
  the `history` rows, and report item, quantity, and total. Other people
  at the table may add orders to the same history, so distinguish the
  items this session submitted from the history total. If completion
  cannot be confirmed, say so and do not resubmit.
- Report in plain terms, not raw CLI transcripts, unless asked.
