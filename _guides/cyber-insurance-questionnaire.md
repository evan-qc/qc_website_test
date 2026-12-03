---
title: "The cyber insurance questionnaire, answered"
rank: 40
seo_title: "Cyber Insurance Questionnaire: What Insurers Ask and Why | Quantify"
description: "What the cyber insurance questionnaire is really asking, in plain language: MFA, backups, endpoint protection, patching, training, and response plans."
summary: "What the questionnaire is really asking, in plain language, and what to fix before you answer."
services: [cybersecurity, it-support]
# TODO(guide): retool with Conner's field notes: the questions he sees most
# on North Country renewals, our assessment fee and timeline, and a client
# example we have permission to describe (ledger Q6, Q8).
links:
  - label: "Microsoft 365 or Google Workspace"
    url: "/guides/microsoft-365-or-google-workspace/"
---
The cyber insurance application used to be a page. Now it's a questionnaire full of acronyms, and a lot of small organizations answer it by guessing. That's risky in both directions: answer "no" and the premium jumps, answer "yes" when it isn't true and you may have a problem at claim time.

Here's what the common questions are actually asking. Every insurer's form is different, but most cover the same ground.

## "Do you require multi-factor authentication?"

MFA means a second step beyond the password, like a code on a phone. Insurers usually ask about it in three places: **email, remote access** (anything that lets someone in from outside the office), and **administrator accounts**. "Some people have it" is not a yes. They want it required, for everyone, in each place they ask about.

## "Do you back up your data, and are backups protected?"

They want to know you can recover from ransomware without paying. That means backups that are **separate from your normal systems** (offline, or locked so they can't be changed or deleted), that cover **what actually matters**, and that have been **tested by restoring something**. Files synced to the cloud are not, by themselves, a backup.

## "Do you use endpoint detection and response (EDR)?"

Endpoints are your computers and servers. EDR is security software that watches for suspicious behavior and can stop it, a step beyond basic antivirus. They want it on every device, managed by someone who actually looks at the alerts.

## "How quickly do you patch?"

Patching is installing security updates. They want updates applied promptly, critical ones fast, and **no systems running software the maker no longer supports**. An old server in a closet counts.

## "Do employees get security awareness training?"

Many attacks start with an email. They want regular training, and often simulated phishing emails to test it.

## "Do you have an incident response plan?"

A written answer to "what do we do if we're hit?": who to call (including the insurer's hotline), how to disconnect, who decides, how to talk to customers. It doesn't need to be long. It needs to exist before you need it.

## Also common

- **Email filtering** for spam, phishing, and malicious attachments.
- **Who has admin rights.** Fewer is better, and not on everyday accounts.
- **Vendor access.** Which outside companies can get into your systems, and how.
- **Payment verification.** How you confirm a request to change bank details or wire money, by calling a known number rather than replying to the email.

## How to answer

- **Answer what's true today,** not what you plan to do next month.
- **If the honest answer is "no," fix it before renewal** if you can. Several of these, like MFA on email, can often be turned on quickly.
- **Get an independent read** if your IT vendor is also the one grading their own work.

The questionnaire is a decent checklist even if you never buy a policy. An organization that can honestly answer "yes" to these is much harder to knock over.
