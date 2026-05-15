# NVA Integrated Services: API Strategy & Security Protocols (Phase 2)

## 1. Security Infrastructure: "The Institutional Vault"
All communications are governed by a multi-layered security protocol designed for high-stakes enterprise environments.

### A. Authentication & Identity
- **Protocol:** OpenID Connect (OIDC) over OAuth 2.1.
- **Biometric Handshake:** 
  - Mobile devices perform local biometric validation (FaceID/Fingerprint).
  - On success, the device signs a challenge using a hardware-backed private key (Secure Enclave/TPM).
  - The server verifies the signature against the stored public key hash.
- **Multi-Factor Authentication (MFA):** Mandatory TOTP or Push-based verification for all administrative actions and payroll access.

### B. Data Encryption Standards
- **At Rest:** AES-256-GCM encryption for all PII (Personally Identifiable Information) and financial records.
- **In Transit:** TLS 1.3 with mandatory certificate pinning for mobile applications to prevent man-in-the-middle (MITM) attacks.
- **Field-Level Encryption:** Sensitive fields like `BiometricTemplateHash` and `GrossPay` are encrypted before being sent to the database layer.

## 2. API Architecture

### A. Core Gateway Patterns
- **Restful Microservices:** Modular endpoints for Attendance, Payroll, Compliance, and Sector Extensions.
- **Rate Limiting:** IP-based and User-ID based throttling to prevent Brute Force and DoS attacks.
- **Versioning:** Header-based versioning (e.g., `X-API-Version: 2024-05-01`).

### B. Principal Endpoints (High-Level)

#### /identity
- `POST /auth/biometric/challenge`: Initiates the secure handshake.
- `POST /auth/biometric/verify`: Completes authentication with signed payload.

#### /vault (Compliance & Logs)
- `GET /vault/audit-logs`: Retrieves immutable logs (Admin only).
- `POST /vault/compliance/verify`: Validates regional data residency status.

#### /workforce (Daily Ops)
- `POST /attendance/punch`: Submits GPS + Biometric verified attendance event.
- `GET /payroll/slips/{id}`: Retrieves encrypted payslip PDF stream.

#### /sectors (Specialized)
- `GET /sectors/manufacturing/metrics`: Real-time plant throughput data.
- `GET /sectors/renewables/compliance`: Site-specific HSE scores.

## 3. Data Residency & Sovereignty
- **Dynamic Routing:** API Gateway routes requests to regional data centers based on the employee's `ResidencyNodeID` to comply with local labor laws (e.g., GDPR, SOC2).
- **Auditability:** Every API call is logged to the immutable `SecurityAuditLog` with a SHA-256 integrity hash.