# Requirements Document: Send Money Feature

**Jira Reference:** Epic SCRUM-7 — "Send Money Feature"

## Goal
Allow a logged-in user to transfer money to another registered user within the app.

## Business Requirement
The app must allow a user to send a specified amount of money to another registered user, with confirmation before the transfer completes and a notification after.

## Key Business Rules
- User must have sufficient balance to cover the transfer
- Minimum transfer amount: ₹1; Maximum: ₹1,00,000 per transaction
- Recipient must be a verified, registered user
- User must confirm the transaction before it's final
- Both sender and recipient receive a notification on completion
