# 2026-12-22-205601 — Gmail: an optional create-only drafts sign-in, not locked to Touch ID; sends keep the scan

- **Status:** accepted
- **Date:** 2026-12-22
- **Deciders:** Utkarsh Upadhyay
- **Scope:** gmail
- **Supersedes / Amends:** amends [2026-12-03-f7e496](./2026-12-03-f7e496-gmail-read-only-sign-in-without-touch-id.md)

## Context
The owner wants an assistant to prepare email and to press Send themselves in Gmail, without a fingerprint for each
draft. The assistant must still be unable to send. ADR f7e496 kept drafts behind the scan because every Gmail
permission that could create a draft could also send, and named a drafts-only permission as its reversal trigger.

Google now has one: **`gmail.drafts.create`** ("Compose new draft emails"). The Gmail API's discovery document
(revision 20261214) accepts it for `users.drafts.create` and for neither `users.drafts.send` nor
`users.messages.send`. The scopes page and the REST reference pages don't list it yet.

## Decision
- **`gmail-send login --drafts`** adds an optional sign-in through the same OAuth client and loopback flow, asking
  Google only for `gmail.drafts.create`, `openid` and `email`. It is stored **unsealed** in
  `~/.gmail-send/drafts.json` (0600, folder 0700): no Touch ID to create it or to use it.
- **It can only create drafts.** The sign-in is refused, and nothing is stored, if Google grants any other scope
  beyond identity, or if it is for a different account from the main sign-in. Each use asks Google for a key limited
  to `gmail.drafts.create` and refuses one that comes back broader.
- **With it, `--draft` needs no scan**, attachments and HTML included. A draft reply also has to read the original, so
  it is scan-free only with the read sign-in too; without that, its one scan stays.
- **Sends are unchanged:** one Touch ID scan each, through the sealed sign-in, or an armed pattern (ADR c41e0b).
- **`gmail.drafts` is not used**, though it would allow editing and deleting drafts: Google describes it as able to
  send, and it would let a local process rewrite a draft the owner has already checked.
- **`gmail-send logout --drafts`** deletes only this sign-in; `gmail-send logout` deletes all of them.
- **Without it, nothing changes:** drafts ask for Touch ID.

## Assumptions
- 1. Google refuses to send with `gmail.drafts.create`. Checked live on 2026-12-22: `drafts.send`, `messages.send`
     and reading a message each answered HTTP 403, while a threaded reply draft with an attachment was created.
- 2. The owner accepts that any process running as the owner can add drafts to the mailbox without a prompt.
- 3. The owner reads each draft (recipients, text, attachments) in Gmail before sending it.

## Reversal triggers
- Revisit if Google ever accepts `gmail.drafts.create` for sending: run `gmail-send logout --drafts` at once.
- Revisit if Google withdraws the scope: drafts then go back behind the scan.
- Revisit if a draft the owner didn't ask for is ever sent by mistake.

## Consequences
- Preparing mail is silent; the approval moves from the Touch ID prompt to the owner's Send click in Gmail.
- New residual risk: a session steered by text it read, or any local process, can leave a convincing draft, in a real
  thread if it knows the thread's id. It can't send it, read it back, change it or delete it.
- A revised draft is a **new** draft: the old one stays until the owner discards it.
- One more consent screen, once, for owners who want it.

## Alternatives considered
- An unsealed `gmail.compose` sign-in: rejected in f7e496, and still: it can send.
- The hosted connector's `create_draft`: its attachments must pass through the model as base64, it documents no
  reply-all handling, and allowing it relaxes a deny rule on a sign-in that can send.
- A Google Apps Script endpoint that only creates drafts: another service to keep, not needed now.
- Keep the scan on drafts: safest against unwanted drafts; rejected by the owner, who approves by sending.

## What changed since 2026-12-03-f7e496
Its premise that Google has no permission for drafts without sending no longer holds.
