---
title: WhatsApp and Signal Temporarily Disabled
date: 2026-12-15 09:30:00
resolved: false
# resolvedWhen: 2026-12-15 16:15:00
# Possible severity levels: down, disrupted, notice
severity: disrupted
informational: true
affected:
  - Link Helpdesks
section: issue
---
*Update* - Hi, as we aim to restore Whatsapp and Signal as soon as possible, we are temporarily disabling user registration, 
and as a preventative measure we will be disabling all non-organisational user accounts. 
All users will have to re-verify their accounts when logging back into the helpdesk.
Please contact us to have your account re-enabled if you have any issues logging in.

---
*Update* - We have identified a bug that allows an unauthenticated user to complete a flow
that allows them to create messages that appear to come from Signal and WhatsApp.
There is no evidence that the unauthenticated user can access or exfiltrate any helpdesk data,
or that any helpdesk data has been accessed.

We are currently exploring measures to restrict this capability in Zammad,
expect disruptions to Signal and Whatsapp connectivity as we work to update this.

---
Signal and WhatsApp channels have been taken offline temporarily while we are investigating an issue.

The helpdesks themselves will remain online with Telegram and Email channels still functional.