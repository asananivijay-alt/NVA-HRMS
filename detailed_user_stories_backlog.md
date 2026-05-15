# NVA Integrated Services: Detailed Functional User Stories (Backlog)

This document maps the high-fidelity designs and API protocols to granular, developer-ready user stories.

## 1. Core Platform: The Institutional Vault (Security & Auth)
*   **US-1.1: Biometric Handshake (Login)**
    *   **As an Employee/Admin,** I want to authenticate using my device's native biometrics (FaceID/Fingerprint) and a hardware-backed signature, so that my account remains secure even if my password is compromised.
    *   **Acceptance Criteria:**
        *   System triggers local biometric prompt upon app launch.
        *   Secure Enclave signs a server-issued challenge on success.
        *   Server validates signature against stored public key hash.
        *   Failures revert to mandatory MFA (Push/TOTP).
*   **US-1.2: Immutable Audit Logging**
    *   **As a Compliance Officer,** I want every sensitive action (payroll access, settings change, login) to be logged in an immutable SHA-256 hashed ledger, so that I have a tamper-proof record for audits.
    *   **Acceptance Criteria:**
        *   Log entry includes: UserID, Action, Timestamp, IP, Geo, and Integrity Hash.
        *   Logs are readable only by users with 'Alpha' security clearance.

## 2. Workforce Operations (Mobile Suite)
*   **US-2.1: Secure Geo-Fenced Attendance**
    *   **As an Employee,** I want to "Punch In" only when I am within the designated GPS micro-fence of my worksite, so that my attendance data is accurate and verifiable.
    *   **Acceptance Criteria:**
        *   App fetches current coordinates and compares them against `fence_id` coordinates.
        *   "Punch" button is disabled if outside the radius.
        *   Requires biometric verification at the moment of punching.
*   **US-2.2: OCR-Driven Expense Filing**
    *   **As a Manager,** I want to scan a physical receipt and have the system automatically extract the vendor, date, and amount using OCR, so that I can file reimbursements in seconds.
    *   **Acceptance Criteria:**
        *   Camera interface with auto-cropping for receipts.
        *   AI extraction maps data to `ExpenseEntry` schema.
        *   Immediate submission to the approval workflow.

## 3. Sector-Specific Command (Desktop)
*   **US-3.1: Manufacturing Throughput Monitoring**
    *   **As a Plant Manager,** I want to view real-time throughput metrics and safety incident logs for specific shifts, so that I can optimize production and maintain HSE compliance.
    *   **Acceptance Criteria:**
        *   Dashboard integrates data from `/sectors/manufacturing/metrics`.
        *   Visual alerts for safety incidents or throughput drops below 85%.
*   **US-3.2: Renewables Compliance Tracking**
    *   **As a Site Supervisor,** I want to monitor HSE compliance scores for remote wind/solar sites, so that I can ensure operational integrity in high-stakes environments.
    *   **Acceptance Criteria:**
        *   Map-based view of sites with color-coded compliance status.
        *   Drill-down into `ComplianceCertificates` per site.

## 4. Lifecycle & Talent
*   **US-4.1: AI-Ranked Recruitment Pipeline**
    *   **As a Hiring Manager,** I want to see candidates ranked by a sector-specific AI skill score, so that I can focus on the most qualified talent for technical roles.
    *   **Acceptance Criteria:**
        *   Resume parsing maps to `EmployeeProfile` templates.
        *   Scoring weighted by sector (e.g., Renewable energy experience given 1.5x weight for site roles).
*   **US-4.2: 360° Predictive Appraisals**
    *   **As an Executive,** I want to see "Retention Risk" indicators based on appraisal feedback and engagement patterns, so that I can proactively address potential attrition.
    *   **Acceptance Criteria:**
        *   Risk score calculated from appraisal sentiment and 'Agility Metrics'.
        *   Automated notification for 'High Risk' high-performers.