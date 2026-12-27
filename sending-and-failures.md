---
title: Sending and failures
---

When you click **Send**, your email joins a sending queue and goes out in the background, usually within a minute.
If your mail server won't accept it, Grow CRM tries again, then tells you.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## How an email is sent

1. You click **Send**. The email goes straight to **Sent** with the **Sending** label, and you can carry on
   working.
2. Within about a minute, Grow CRM sends it through your own outgoing (SMTP) server, using your login.
3. The **Sending** label disappears and the email's date is set to the time it was sent.
4. A copy is saved in your mail server's Sent folder, so it appears in your other email apps too. Gmail does this by
   itself, so Grow CRM skips this step for Gmail accounts.

While an email shows **Sending**, opening it shows "Your email is being sent".

## When sending fails

If your mail server refuses the email, or can't be reached, Grow CRM tries again on the next runs. After **3 failed
attempts**:

- the email shows a red **Failed** label in **Sent**. Hover over it to see the error from your mail server;
- opening the email shows "This email could not be sent", with the error;
- you get a CRM notification (the bell icon): "Your email could not be sent". The notification doesn't link to the
  email; you'll find it in **Sent**;
- the failure is written to your mailbox's event log, which your administrator can see.

### Common causes

| Cause | What to do |
|---|---|
| Your email password has changed | Update it in **[Mailbox settings](/mailbox-settings)**. |
| Your mail server blocked the connection after several wrong-password logins | Wait for the block to lift, or ask your email provider. |
| A recipient address was refused by your mail server | Check the address. |
| The attachments are too large for your mail server | Send fewer or smaller files. |

### Retrying

Click **Retry**, next to the **Failed** label in the list or on the email itself. The email goes back into the
queue with 3 fresh attempts.

## Holding an email

To stop an email that is still **Sending**, move it to **Trash**. It is held there and not sent. **Restore** puts
it back in **Sent**, and it goes out as normal. Once it has been sent, it can't be recalled.

## When your mailbox is paused

If an administrator pauses your mailbox, queued emails are not sent. They wait and go out once the mailbox is
resumed. See **[Managing mailboxes](/managing-mailboxes)**.
