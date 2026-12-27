---
title: Connecting your mailbox
---

Before you can use the Mailbox, you connect your email account. A short setup wizard asks for your details and
checks that they work before anything is saved.

> New to MailBox? Start with **[Getting started](/getting-started)** (what the module does, where to find it,
> permissions). Those concepts apply to everything below and are not repeated here.

## Before you start

You need the server details for your email account. Your email provider or hosting company can give you these.

| Detail | Typical value |
|---|---|
| Incoming (IMAP) server | e.g. `mail.example.com` |
| Incoming port | **993** with **SSL** |
| Outgoing (SMTP) server | Often the same as the incoming server |
| Outgoing port | **465** with **SSL**, or **587** with **TLS (STARTTLS)** |
| Username | Usually your full email address |
| Password | Your email password (for Gmail, an App Password) |

## Starting the setup

Open **Mailbox** from the main menu. Until you have connected an account, you see **Set up your mailbox**:
"Connect your email account to send and receive email right here in the CRM." Click **Get Started**.

The wizard has three steps: **Basic Details**, **Incoming Mail (IMAP)** and **Outgoing Mail (SMTP)**. Use
**Previous** to go back a step. What you have entered is kept.

## Step 1: Basic Details

| Field | What to enter |
|---|---|
| **Email Provider** | **cPanel / Other** for most accounts, or **Gmail**. |
| **Your Name** | The name people see when you email them. Filled in from your profile. |
| **Email Address** | The address you send from. Filled in from your profile. |
| **Signature** | Optional. Added to new emails, replies and forwards. |

Click **Next**.

## Step 2: Incoming Mail (IMAP)

| Field | What to enter |
|---|---|
| **Host** | Your incoming mail server. |
| **Port** and **Encryption** | **SSL**, **TLS (STARTTLS)** or **None**. The default is port 993 with SSL. |
| **Username** | Filled in with your email address. Change it if your provider uses something else. |
| **Password** | Your email password. |
| **Leave a copy of emails on the mail server** | Ticked by default. See below. |
| **Allow self-signed certificates** | Tick this only if your mail server uses a self-signed security certificate. It applies to both incoming and outgoing mail. |

Click **Verify & Continue**. Grow CRM logs in to your mail server to check the details. If it can't, you see why,
for example "The username or password was not accepted by the mail server" or "Could not connect to the incoming
mail (IMAP) server". Correct the details and try again.

When the check passes, you see "Your incoming mail settings have been verified" and move to step 3.

### Leave a copy of emails on the mail server

- **Ticked (recommended):** your emails stay on the mail server, so your other email apps keep working as before.
- **Unticked:** once an email has been downloaded from your **Inbox** into the CRM, it is deleted from the mail
  server's Inbox. Other folders are never touched. Use this only if the CRM is the only place you read your email.

## Step 3: Outgoing Mail (SMTP)

| Field | What to enter |
|---|---|
| **Host** | Your outgoing mail server. Filled in with your incoming server. |
| **Port** and **Encryption** | The default is port 465 with SSL. Port 587 usually uses **TLS (STARTTLS)**. |
| **Use the same username and password as incoming mail** | Ticked by default. Untick it to enter a separate **Username** and **Password** for outgoing mail. |

Click **Connect Mailbox**. Grow CRM checks both the incoming and the outgoing connection. When both work, the
mailbox is saved and you see "Your mailbox has been connected. Your emails will appear within a few minutes."

## Gmail

Gmail does not accept your normal Google password here. When you choose **Gmail**, the wizard fills in Gmail's
servers for you and shows this note:

"Gmail requires an App Password. Turn on 2-Step Verification in your Google account, create an App Password and
use it as your password here."

Use your Gmail address as the username and the App Password as the password.

## After connecting

- Your recent email history is imported first, from your Inbox, Sent, Junk and Trash folders. How far back it
  goes is set by your administrator (60 days by default). A large mailbox can take several checks to import.
- After that, new emails are fetched every few minutes. See **[How syncing works](/how-syncing-works)**.
- Grow CRM finds your server's Sent, Junk and Trash folders by their names (for example "Sent Items", "Spam" or
  "Deleted Items"). If one can't be found, that folder is used in the CRM only.

## Next steps

- **[Reading email](/reading-email)**: find your way around the mailbox.
- **[Mailbox settings](/mailbox-settings)**: change your details or signature later.
