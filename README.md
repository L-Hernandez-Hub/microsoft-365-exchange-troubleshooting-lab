# Microsoft 365 Exchange Online Troubleshooting Lab

## Objective 
Simulate and troubleshoot common Exchange Online support issues by restoring mailbox access after license removal, resolving shared mailbox delegation problems, and verifying email delivery using Message Trace on a Microsoft 365 environment.

---

## Lab Environment 
- Microsoft 365 Developer / Business test tenant
- Microsoft Admin Center
- Exchange Online
- Outlook

---

## Scenario 1: Mailbox License Issue

### Problem 
User was unable to receive emails. Sender received a Non-Delivery Report indicating the recipient could not be found.

![Screenshot 1](Screenshots/1-non-delivery-report.png)

---

### Root Cause
Mailbox for the recipient was not provisioned due to missing Exchange Online license.

![Screenshot 2](Screenshots/2-license-missing.png)

---

### Resolution & Verification
Reassigned Microsoft 365 license to the user, which automatically reprovisioned the mailbox. Successfully sent and received test email, confirming mailbox functionality was restored.

![Screenshot 3](Screenshots/3-verification-email.png)

---

## Scenario 2: Shared Mailbox Permission Issue

### Problem
User was unable to send emails from the shared HR mailbox and received a permission error in Outlook.

![Screenshot 4](Screenshots/4-permission-denied.png)

---

### Root Cause
Reviewed mailbox delegation settings in Exchange Admin Center and found the user had Full Access but was missing `Send As` permission, preventing the user from sending emails as the shared mailbox.

![Screenshot 5](Screenshots/5-root-cause.png)

### Resolution & Verification
Granted `Send As` permission to the user. User successfully sent email from the shared mailbox, confirming permissions were correctly applied.

![Screenshot 6](Screenshots/6-verification.png)

---

## Scenario 3: Email Delivery Verification (Message Trace)

### Problem 
User reported that an email was sent but not received on the other end.

![Screenshot 7](Screenshots/7-email-sent.png)

---

### Investigation
Used Message Trace in Exchange Admin Center to investigate. The trace showed the message status as Delivered, confirming Exchange successfully delivered the email.

![Screenshot 8](Screenshots/8-message-trace.png)

### Verification 
Verified the email was present in the recipient’s mailbox, confirming successful delivery and ruling out an Exchange-related issue.

![Screenshot 9](Screenshots/9-email-confirmed.png)

---

## Key Takeaways
- Exchange mailboxes depend on proper license assignment.
- Missing `Send As` permission prevents sending from shared mailboxes.
- Message Trace is used to confirm whether an email was delivered or not.
- Not all email issues are system failures, many are configuration or user-side issues.