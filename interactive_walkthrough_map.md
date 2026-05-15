# NVA Integrated Services: Interactive Walkthrough Map

This document maps the production-ready frontend code screens into a logical interactive flow for demonstration and validation.

## 1. Authentication & Entry
*   **Start:** {{DATA:SCREEN:SCREEN_17}} (Code: Biometric Auth Handshake)
*   **Action:** Successful biometric scan.
*   **Result (Success):** {{DATA:SCREEN:SCREEN_26}} (Code: Success Feedback) -> Directs to Dashboard.
*   **Result (Failure):** {{DATA:SCREEN:SCREEN_58}} (Code: Access Denied Feedback).

## 2. Workforce Operations (The "On-the-Ground" Journey)
*   **Attendance:** {{DATA:SCREEN:SCREEN_57}} (Code: Secure GPS Punch-In)
    *   *Interaction:* User punches in within the geofence.
    *   *Result:* Success confirmation and ledger entry.
*   **Expenses:** {{DATA:SCREEN:SCREEN_76}} (Code: OCR Expense Vault)
    *   *Interaction:* Capture receipt -> AI extraction -> Verify.
    *   *Result:* Submission to Audit Vault.
*   **Data Residency:** {{DATA:SCREEN:SCREEN_38}} (Code: Global Data Residency Vault)
    *   *Interaction:* Verify node location and integrity hash.

## 3. Executive Command (The "Institutional Vault")
*   **Main Command:** {{DATA:SCREEN:SCREEN_48}} (Code: Executive Command Dashboard)
    *   *Drill-down 1:* {{DATA:SCREEN:SCREEN_65}} (Code: Recruitment Intelligence)
    *   *Drill-down 2:* {{DATA:SCREEN:SCREEN_51}} (Code: Expense & Audit Vault)
*   **System Admin:** {{DATA:SCREEN:SCREEN_31}} (Code: Alpha-Level System Settings)
    *   *Action:* Manage encryption keys or review security event logs.

## 4. Market Presentation
*   **Brand Entry:** {{DATA:SCREEN:SCREEN_72}} (NVA Integrated Services Official Landing Page)
*   **The Pitch:**
    *   {{DATA:SCREEN:SCREEN_49}} (Title Slide)
    *   {{DATA:SCREEN:SCREEN_21}} (Value Proposition)
    *   {{DATA:SCREEN:SCREEN_14}} (Specialized Ecosystem)
    *   {{DATA:SCREEN:SCREEN_71}} (Security Architecture)
    *   *Pending:* Technical Implementation Overview.
