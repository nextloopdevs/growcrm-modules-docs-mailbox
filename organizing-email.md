---
title: Organizing email
---

Mark emails as read or unread, move them to Junk or Trash, bring them back, or delete them for good. What you do in
the CRM is also done on your mail server, so your other email apps stay in step.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## Working with several emails

In the email list, tick the emails you want, then click a button in the toolbar. The checkbox at the left of the
toolbar selects every email on the page. If nothing is ticked, you see "Please select at least one email".

The buttons depend on the folder you are in:

| Folder | Buttons |
|---|---|
| **Inbox** | **Mark as read**, **Mark as unread**, **Move to junk**, **Move to trash** |
| **Drafts** | **Delete forever** |
| **Sent** | **Mark as read**, **Mark as unread**, **Move to junk**, **Move to trash** |
| **Junk** | **Mark as read**, **Mark as unread**, **Not junk**, **Move to trash** |
| **Trash** | **Mark as read**, **Mark as unread**, **Restore**, **Delete forever** |

Hover over an icon to see its name.

## Working with one email

When you are reading an email, the same actions are at the top of the page: **Mark as unread**, **Move to junk**
(Inbox and Sent), **Not junk** (Junk), **Move to trash**, **Restore** and **Delete forever** (Trash). After the
action, you go back to the folder.

## What each action does

| Action | What happens |
|---|---|
| **Mark as read** / **Mark as unread** | Changes the email's bold styling and the unread count. |
| **Move to junk** | Moves the email to **Junk**. |
| **Not junk** | Moves the email back to **Inbox**. |
| **Move to trash** | Moves the email to **Trash**. Nothing is deleted yet. |
| **Restore** | Moves the email from **Trash** back to the folder it came from, or to **Inbox** if that isn't known. |
| **Delete forever** | Deletes the email and its attachments for good. Only in **Trash** and **Drafts**. |

**Delete forever** asks you to confirm: "The selected emails will be permanently deleted. This cannot be undone."

Trash is never emptied automatically. Emails stay there until you delete them forever.

## On your mail server

Each action is also made on your mail server, in the background, usually within a minute:

- read and unread are set on the server's copy;
- moves go to the matching server folder (Junk, Trash or Inbox);
- **Delete forever** deletes the server's copy too.

This only applies to emails that came from your mail server. Drafts and emails still waiting to be sent exist only
in the CRM. If your server has no Junk or Trash folder that Grow CRM could find, moving to that folder happens in
the CRM only.

If your mailbox has been paused by an administrator, the server changes wait until it is resumed. See
**[How syncing works](/how-syncing-works)**.

## Emails that are still sending

Moving an email that is still **Sending** to **Trash** holds it: it is not sent. **Restore** puts it back in
**Sent**, and it goes out as normal. See **[Sending and failures](/sending-and-failures)**.
