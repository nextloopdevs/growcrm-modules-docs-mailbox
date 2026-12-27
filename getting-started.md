---
title: Getting started
---

The MailBox module gives every team member their own email inbox inside Grow CRM. Each person connects their
existing email account (cPanel hosting, Gmail and most other providers), then reads, sends, replies to and organizes
their email without leaving the CRM.

Grow CRM works with your mail server; it does not replace it. Emails stay on your mail server, a copy is kept in
the CRM, and the changes you make in the CRM (read, junk, trash, delete) are made on the server too.

## Requirements

- **The CRM's scheduled tasks (cron job) must be running.** New emails are fetched and sent emails go out in the
  background, every minute. Without the cron job, nothing arrives and nothing is sent. See
  **[How syncing works](/how-syncing-works)**.
- **An email account with IMAP and SMTP access that logs in with a password.** Gmail needs an App Password. See
  **[Connecting your mailbox](/connecting-your-mailbox)**.
- **Microsoft 365 and Outlook.com accounts are not supported yet.**

## Where to find it

| Where | What it opens |
|---|---|
| **Mailbox** in the main menu | Your mailbox. A red count shows how many unread emails are in your Inbox. |
| **My Mailbox** in your profile menu (top right) | Your mailbox. |
| The settings (gear) icon on the mailbox page | **Mailbox Settings**: your account details and signature. See **[Mailbox settings](/mailbox-settings)**. |
| **Settings → Mailbox → General Settings** (admins) | How often mailboxes are checked and how much history is imported. See **[General settings](/general-settings)**. |
| **Settings → Mailbox → Mailboxes** (admins) | Every connected mailbox, with pause, delete and an event log. See **[Managing mailboxes](/managing-mailboxes)**. |

## Permissions

- **Every team member** gets the Mailbox. Each person only ever sees their own mailbox.
- **Clients** don't get the Mailbox. They have no menu item and cannot open the pages.
- **Settings → User Roles** lists a permission level for this module, but it has no effect. Every team member has
  access, whatever level is set.
- The **Settings → Mailbox** pages are part of the CRM's settings, so only team members with the
  **Administrator** role can use them.
- **Administrators cannot read anyone's email.** The admin pages show a mailbox's status, counts and event log,
  never its emails.

## Key concepts

| Term | Meaning |
|---|---|
| **Mailbox** | One team member's connected email account. Each team member can connect one mailbox. |
| **IMAP (incoming mail)** | How Grow CRM reads your email from your mail server. |
| **SMTP (outgoing mail)** | How Grow CRM sends email, using your own mail server and login. The CRM's own email settings are never used for your mailbox. |
| **Folders** | **Inbox**, **Drafts**, **Sent**, **Junk** and **Trash**. Drafts are kept in the CRM only. |
| **Check** | A visit to your mail server to fetch new emails, every few minutes. |
| **Sending queue** | Sent emails are queued and go out within a minute or so. See **[Sending and failures](/sending-and-failures)**. |

## Uninstalling

Uninstalling the module deletes every mailbox and every email stored in the CRM. Emails on your mail servers are
not affected. Attachment files that were saved by the module are left in the CRM's file storage.

## What is not included

There are no starred emails, labels or custom folders. Changes made in another email app (on your phone, for
example) after an email has reached the CRM are not copied back into the CRM. Emails are not linked to client or
project records. See **[How syncing works](/how-syncing-works)**.

## Next steps

- **[Connecting your mailbox](/connecting-your-mailbox)**: set up your email account.
- **[Reading email](/reading-email)**: find your way around the mailbox.
- **[Composing and sending](/composing-and-sending)**: write, reply and forward.
