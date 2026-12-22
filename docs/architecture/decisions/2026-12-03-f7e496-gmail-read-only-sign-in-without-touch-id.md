# 2026-12-03-f7e496 — Gmail: an optional read-only sign-in, not locked to Touch ID; sends and drafts keep the scan

- **Status:** amended by [2026-12-22-205601](./2026-12-22-205601-gmail-create-only-drafts-sign-in-without-touch-id.md)
- **Date:** 2026-12-03
- **Deciders:** Utkarsh Upadhyay
- **Scope:** gmail
- **Supersedes / Amends:** amends [2026-11-05-847f76](./2026-11-05-847f76-gmail-replies-read-headers-behind-their-own-scan.md)

## Context
Under ADR 847f76 the one email being answered is read inside the reply's Touch ID scan, because the only sign-in
`gmail-send` holds is the sealed one. So `--reply-to … --dry-run`, which sends nothing, still costs a scan, and
`signature --refresh` does too. The owner found a prompt for reading needless: reading should never ask, and only
sending should. A scan that times out on a dry run also blocks the session that asked for it.

Google has **no Gmail permission that allows drafts without also allowing sending**: `gmail.compose` covers both,
and `gmail.send` can't create drafts. So "drafts without a prompt" can't be granted without also granting "sends
without a prompt" to anything that holds the credential. Making drafts prompt-free was offered and declined for
that reason. Only reading is unlocked.

## Decision
- **`gmail-send login --read`** adds a second, optional sign-in through the same OAuth client and loopback flow,
  asking Google only for `gmail.readonly`, `openid` and `email`. It is stored **unsealed** in
  `~/.gmail-send/read.json` (0600, folder 0700): no Touch ID to create it or to use it.
- **It can only read.** The sign-in is refused, and nothing is stored, if Google grants any scope beyond reading and
  identity, or if it is for a different account from the main sign-in. Each use asks Google for a key limited to
  `gmail.readonly` and refuses one that comes back broader.
- **With it, reading needs no scan:** the reply lookup (`--reply-to`, with or without `--dry-run`) and
  `signature --refresh`.
- **Sends and drafts are unchanged: one Touch ID scan each**, through the sealed sign-in. A reply reads the original
  first and then asks, so its prompt now **names every recipient** (reply-all included), the thread and the subject,
  instead of "everyone on it".
- **Without it, nothing changes:** replies read inside their one scan, as in 847f76.
- **`gmail-send logout --read`** deletes only the read sign-in; `gmail-send logout` deletes both. `status` says
  whether reading asks.

## Assumptions
- 1. The owner accepts that, with the read sign-in present, any process running as the owner can read the whole
     mailbox without a prompt (owner, 2026-12-03).
- 2. Google issues a refresh token limited to the scopes asked for in that consent when `include_granted_scopes`
     isn't set (Google's documented behaviour; checked live at the owner's `login --read`).
- 3. Reading mail for context still belongs to the hosted connector; `gmail-send` reads only the email being
     answered and the owner's signature (unchanged from 847f76 Assumption #3).

## Reversal triggers
- Revisit if a read-only credential is ever used to read mail the owner didn't expect (remove it: `logout --read`).
- Revisit if Google adds a drafts-only scope: drafts could then go prompt-free without opening sends.
- Revisit if Google starts granting more than was asked for: the login check then refuses every read sign-in.

## Consequences
- Dry runs and signature refreshes are silent; a reply is one scan, with a prompt that names the people.
- New residual risk, accepted by the owner: the read sign-in on disk lets any local process, including an agent
  session steered by text it read, read the owner's Gmail until it is removed or revoked at Google. It cannot send,
  draft, change or delete mail.
- One more consent screen, once, for owners who want it.

## Alternatives considered
- Keep reading behind the scan (847f76): safest; rejected by the owner, who wants reading prompt-free.
- Unlock drafts too (an unsealed `gmail.compose` sign-in): declined, because the same credential can send, so "sends
  need a scan" would be only a check in `gmail-send`'s code that any process reading the file skips.
- Cache an hour-long read key after each scan: still a scan per hour, and a key on disk anyway.
- Read through the hosted connector instead: the connector gives no raw headers to thread with, and the caller would
  retype someone else's email (rejected in 847f76).
- Keep the read sign-in in the login Keychain: no stronger against a process running as the owner, and needs a
  helper change.

## Dissent
Claude argued for keeping reading behind the scan: the Touch ID lock was the one layer stopping a local process from
reading the mailbox, and the hosted connector already reads without a prompt. The owner decided to unlock reading
only, and declined unlocking drafts once it was clear the Gmail scope would also unlock sending.
