---
title: Managing mailboxes
---

Administrators can see every connected mailbox, spot connection problems, pause a mailbox, or delete it. You never
see anyone's emails: only their status, counts and an event log.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## The mailboxes list

Go to **Settings → Mailbox → Mailboxes**. Each team member who has connected a mailbox has one row. Team members who
have not set one up are not listed. If no one has, you see "No mailboxes have been set up yet".

| Column | What it shows |
|---|---|
| **User** | The team member. |
| **Email Address** | The mailbox's email address. |
| **Status** | **Active** or **Paused**. |
| **Connection** | **OK**, or **Error** when the last check or server update failed. Hover over **Error** to see why. |
| **Unread** | Unread emails in the Inbox. |
| **Sent** | Emails in the Sent folder. |
| **Deleted** | Emails in the Trash. |
| **Last Checked** | When the mailbox was last checked for new email, or **Never**. |
| **Action** | **Event Log**, **Pause** or **Resume**, and **Delete Mailbox**. |

Click a column heading to sort the list.

## Connection errors

A mailbox shows **Error** when Grow CRM could not log in to its mail server, or could not fetch from or update one of
its folders. The team member sees "There is a problem connecting to your mailbox. Please check your mailbox
settings." on their mailbox page.

The error clears by itself after the next successful check, or when the team member saves working details in their
**[Mailbox settings](/mailbox-settings)**. A failed send does not mark the mailbox as **Error**; it is shown on the
email itself (see **[Sending and failures](/sending-and-failures)**).

## The event log

Click **Event Log** to see the latest 100 entries for a mailbox, newest first.

| Column | What it shows |
|---|---|
| **Date** | When it happened. |
| **Type** | **Connection**, **Fetch**, **Send**, **Sync** (changes made on the mail server) or **Account**. |
| **Status** | **Info** or **Error**. |
| **Message** | What happened, with technical details from the mail server underneath when there are any. |

Typical entries are "Mailbox connected successfully", "Mail folders detected", "New emails were fetched", "Could not
connect to the IMAP server", "Sending an email failed" and "An email could not be sent after 3 attempts".

If you see "The stored password could not be read. The mailbox details need to be entered again.", ask the team
member to enter their password again in their mailbox settings.

Entries older than 30 days are removed automatically.

## Pausing a mailbox

Click **Pause** to stop a mailbox completely:

- no new emails are fetched;
- queued emails are not sent;
- changes are not made on the mail server;
- the team member can't open their mailbox. They see "Your mailbox is unavailable" and "Your mailbox has been paused
  by the administrator. Please contact your administrator for more information."

Nothing is deleted. Click **Resume** to start everything again: waiting emails are sent and new emails are fetched.

## Deleting a mailbox

Click **Delete Mailbox** and confirm: "This will delete the mailbox and all of its emails stored in the CRM. Emails
on the mail server will not be affected."

Everything stored in the CRM for that mailbox is deleted: emails, attachments, drafts, emails waiting to be sent,
and the event log. The next time the team member opens **Mailbox**, they see **Set up your mailbox** and can connect
an account again.

Deleting a team member from the CRM does not remove their mailbox, and it keeps being checked for new email. When a
team member leaves, delete their mailbox here as well.
