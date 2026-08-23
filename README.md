# Production Incident: MFA OTP Delivery Failure

> A production incident simulation showing how a single self-hosted SMTP dependency can impact MFA OTP delivery, and how to redesign the system for better reliability, fault isolation, and failover.

## Live Incident Flow

**Interactive visualization:**  
[https://YOUR-LINK-HERE](https://vaibhavpatil007.github.io/Production-Incident-MFA-OTP-Delivery-Failure/)

---

## Incident Overview

Imagine a production authentication system where users request an OTP for Multi-Factor Authentication (MFA).

The backend successfully:

- Validates the user
- Generates the OTP
- Stores the OTP with a TTL

But when the backend tries to send the OTP through the self-hosted SMTP server, the SMTP service becomes unreachable.

The result:

```text
SMTP Failure
     ↓
OTP Email Not Delivered
     ↓
User Cannot Complete MFA
     ↓
Authentication Requests May Timeout
     ↓
Retry Load Increases
