# Defect Log: Send Money Feature

## DEF-01: Transfer succeeds even when amount exceeds balance

**Linked Test Case:** TC02
**Linked Story:** SCRUM-5 (Acceptance Criteria 2)
**Severity:** High
**Status:** Open

### Steps to Reproduce
1. Log in with balance ₹500
2. Go to Send Money, select a valid recipient
3. Enter ₹700
4. Tap Continue, then Confirm

### Expected Result
Error should block the transfer (per Story SCRUM-5, AC2).

### Actual Result
Transfer goes through, balance goes negative.
