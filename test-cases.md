# Test Cases: Send Money Feature

**Jira Reference:** SCRUM-8 — "Test Case - Send Money"
**Derived from:** Acceptance criteria in `user-stories.md`

| ID | Test Case | Steps | Expected Result |
|---|---|---|---|
| TC01 | Successful transfer | Select valid recipient, enter ₹500 (balance = ₹1000), confirm | Balance reduces to ₹500, recipient receives ₹500, both notified |
| TC02 | Insufficient balance | Enter amount greater than balance | Error shown, transfer blocked |
| TC03 | Invalid recipient | Search for a non-existent username | No results shown, cannot proceed |
| TC04 | Cancel on confirmation | Reach confirmation screen, tap Cancel | Returns to send screen, no funds deducted |
| TC05 | Minimum amount boundary | Enter ₹0 | Error shown, transfer blocked |
