---
title: Mailbox settings
---

Your **Mailbox Settings** hold your account details and signature. Change them here when your password changes,
when you move to a new mail server, or to update your signature.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## Opening your settings

On the mailbox page, click the settings (gear) icon at the top right. The page uses the same three steps as the
setup: **Basic Details**, **Incoming Mail (IMAP)** and **Outgoing Mail (SMTP)**. Each step is filled in with your
current details. See **[Connecting your mailbox](/connecting-your-mailbox)** for what each field means.

## Changing your details

1. Change what you need on any step and click **Next** or **Verify & Continue** to move on.
2. Leave the **Password** fields blank to keep your current passwords. They show "Leave blank to keep the current
   password".
3. On the last step, click **Save Changes**.

The incoming and outgoing connections are checked again before anything is saved. If a check fails, nothing is
changed.

### Changing your password

When you change your email password with your provider, update it here too. Until you do, your mailbox can't
fetch or send email, and the mailbox page shows "There is a problem connecting to your mailbox. Please check your
mailbox settings."

Some mail servers block your connection for a while after several wrong-password logins. If that happens, wait
and try again, or ask your email provider.

### Moving to a different mail server or account

If you change the incoming **Host** or **Username**, Grow CRM treats it as a new server. It finds the folders
again and imports your recent history from the new server. Emails already in the CRM stay where they are.

## Your signature

The **Signature** field is on the **Basic Details** step. It is added at the top of every new email, reply and
forward, above any quoted text. You can still edit it in each email before sending.

Changing your signature only affects emails you start after saving it.

## Disconnecting your mailbox

**Disconnect Mailbox** is on the **Basic Details** step. You are asked to confirm: "This will remove your mailbox
and all emails stored in the CRM. Emails on your mail server will not be affected."

Disconnecting removes:

- every email stored in the CRM for your mailbox, with its attachments;
- your drafts, which exist only in the CRM;
- any emails still waiting to be sent.

You are taken back to **Set up your mailbox**, and you can connect the same account or a different one.
