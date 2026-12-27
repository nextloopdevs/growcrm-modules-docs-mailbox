---
title: How syncing works
---

This page explains how Grow CRM keeps each mailbox in step with its mail server: when new emails arrive, when sent
emails go out, and what is and isn't copied between the CRM and the server.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## Three background tasks

Three tasks run every minute, as part of the CRM's scheduled tasks (cron job):

| Task | What it does |
|---|---|
| **Fetch** | Checks mailboxes that are due for new emails. |
| **Send** | Sends emails waiting in the sending queue. |
| **Sync** | Makes the changes you made in the CRM (read, unread, moves, deletes) on the mail server. |

If the cron job stops, the mailbox still opens, but nothing new arrives, nothing is sent and nothing is changed on
the server.

## Fetching new email

- A mailbox is due when it was last checked longer ago than **Check for new email every** in
  **[General settings](/general-settings)** (5 minutes by default).
- Each minute, up to **3** due mailboxes are checked, starting with the one that has waited longest.
- Each check looks at four server folders: **Inbox**, **Sent**, **Junk** and **Trash**. It brings in up to **50** new
  emails from each folder. If more are waiting, the rest come in on the next checks.
- The first time, emails from the last **Days of email history to import** (60 by default) are brought in. After
  that, only emails that are new to the server folder.
- An email's read or unread state is taken from the server when it is brought in. Fetching never marks emails as
  read on the server.
- If **Leave a copy of emails on the mail server** is unticked, emails are deleted from the server's Inbox once they
  are in the CRM. See **[Connecting your mailbox](/connecting-your-mailbox)**.
- An email the CRM can't read is skipped and noted in the mailbox's event log, so it doesn't hold up the rest.

## Sending

Each minute, up to **10** queued emails are sent, oldest first, each through its owner's own outgoing (SMTP)
server. An email that fails is tried again on the next runs, up to 3 times. See
**[Sending and failures](/sending-and-failures)**.

## What is copied in each direction

| From the CRM to your mail server | From your mail server to the CRM |
|---|---|
| Read and unread | New emails in Inbox, Sent, Junk and Trash |
| Move to Junk, Not junk, Move to trash, Restore | |
| Delete forever | |
| A copy of each email you send, in the server's Sent folder (not for Gmail, which does this itself) | |

Changes made somewhere else **after** an email has reached the CRM are not copied back. For example:

- reading an email on your phone does not mark it as read in the CRM;
- deleting an email in another email app does not remove it from the CRM;
- moving an email to another folder in another app brings a new copy into the CRM folder it was moved to, if that
  is Inbox, Sent, Junk or Trash. The copy already in the CRM stays where it was.

Drafts are never copied to the server. Other server folders (your own folders, archives) are not brought in.

## Paused mailboxes

A paused mailbox is not fetched, its queued emails are not sent and its changes are not made on the server. Nothing
is lost: everything carries on when it is resumed. See **[Managing mailboxes](/managing-mailboxes)**.

## Connection problems

When a check or a server change fails, the mailbox shows **Error** in **Settings → Mailbox → Mailboxes**, the
details go into its event log, and its owner sees a warning on their mailbox page. Grow CRM keeps trying on every
check, and the error clears by itself once a check works again.

Some mail servers block a connection for a while after several failed logins. A mailbox with a wrong password keeps
failing until the password is corrected in **[Mailbox settings](/mailbox-settings)**.

## Storage

Emails and their attachments are stored in the CRM, so a mailbox takes up space on your CRM server. Deleting emails
forever, disconnecting a mailbox or deleting it in the admin pages frees that space. Event log entries are kept for
30 days.
