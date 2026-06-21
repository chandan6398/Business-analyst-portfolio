# User Stories: Send Money Feature

## Story 1 — SCRUM-5
**As a** user
**I want** to enter an amount and select a recipient
**So that** I can send them money

### Acceptance Criteria
- Given I am logged in, when I open "Send Money," I can search for a recipient by username or phone number
- Given I select a recipient and enter an amount, when the amount exceeds my balance, I see an error and cannot proceed
- Given valid recipient and amount, when I tap "Continue," I see a confirmation screen showing recipient name, amount, and a "Confirm" button

---

## Story 2 — SCRUM-6
**As a** user
**I want** to confirm a transfer before it's sent
**So that** I don't send money by mistake

### Acceptance Criteria
- Given I'm on the confirmation screen, when I tap "Confirm," the transfer is processed and I see a success message
- Given I'm on the confirmation screen, when I tap "Cancel," I return to the send screen with no money deducted
