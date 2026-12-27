---
title: General settings
---

Administrators set how often every mailbox is checked for new email, and how much history is imported when a
mailbox is first connected. These settings apply to all team members.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## Opening the settings

Go to **Settings → Mailbox → General Settings**.

## The settings

| Setting | Options | Default |
|---|---|---|
| **Check for new email every** | 1 minute, 5, 10, 15, 30 or 60 minutes | 5 minutes |
| **Days of email history to import** | 1 to 365 days | 60 days |

Click **Save Changes**.

### Check for new email every

"How often the CRM checks each mailbox for new email." A shorter time means new emails appear sooner, but your CRM
server and your team's mail servers do more work.

Each minute, Grow CRM checks up to **3 mailboxes** that are due, starting with the one that has waited longest. With
a large team, mailboxes can be checked a little less often than this setting. For example, with 20 mailboxes and a
5-minute setting, each mailbox is checked about every 7 minutes. See **[How syncing works](/how-syncing-works)**.

### Days of email history to import

"When a mailbox is first connected, emails from this many days back are imported." This applies to each folder
(Inbox, Sent, Junk and Trash). Older emails stay on the mail server but are not brought into the CRM.

Changing this setting does not affect mailboxes that are already connected. It is used the next time a team member
connects a mailbox, or moves their mailbox to a different server.
