# Enterprise Identity Governance & Lifecycle Management

**Organization:** CamTech Solutions  
**Platform:** Microsoft Entra ID Free  
**Project Type:** Identity and Access Management (IAM)  
**Status:** Completed

## Project Overview

This project demonstrates practical Identity Governance and Administration (IGA) procedures using Microsoft Entra ID.

The lab simulates an enterprise IT environment where an IAM administrator manages employee onboarding, department transfers, and employee offboarding while maintaining appropriate access controls and least privilege.

## Technologies & Concepts

- Microsoft Entra ID
- Identity Lifecycle Management
- Identity Provisioning & Deprovisioning
- Security Groups
- Role-Based Access Control (RBAC)
- Least Privilege
- Session Revocation
- Access Verification
- Identity Governance & Audit Documentation

## 1. Employee Onboarding (JOINER)

**Employee:** Nathan Cooper  
**Employee ID:** EMP-1005  
**Department:** Sales  
**Job Title:** Sales Representative

**Tasks Performed:**
- Created a new employee identity.
- Configured employee department and job title.
- Assigned Sales security group membership.
- Verified account status and access.
- Confirmed no administrative directory roles were assigned.

**Outcome:** Successfully provisioned a new employee identity with appropriate departmental access.

## 2. Department Transfer (MOVER)

**Employee:** Robert Taylor  
**Request ID:** MOV-001  
**Department:** Finance → Human Resources

**Tasks Performed:**
- Reviewed existing employee access.
- Documented simulated manager approval.
- Updated department and job title.
- Removed outdated Finance group membership.
- Assigned HR security group membership.
- Verified updated access.

**Outcome:** Successfully transitioned employee access to reflect new job responsibilities.

## 3. Employee Offboarding (LEAVER)

**Employee:** David Wilson  
**Request ID:** OFF-001  
**Department:** Information Technology

**Tasks Performed:**
- Documented simulated termination authorization.
- Disabled employee account.
- Revoked active sign-in sessions.
- Removed IT security group membership.
- Verified account and access status.

**Outcome:** Successfully demonstrated employee offboarding and access revocation procedures.

## 4. Identity Governance & Audit

Documented employee access changes, simulated authorization records, administrative actions, and final verification results.

The project emphasizes:
- Access authorization.
- Least privilege.
- Employee identity lifecycle management.
- Access removal and verification.
- Administrative accountability.
- Audit documentation.

## 5. Project Evidence

Screenshots documenting account configurations, group memberships, access changes, and verification procedures are included in the `Screenshots` directory.

## 6. Environment & Limitations

This project was completed using Microsoft Entra ID Free.

Manager approvals and HR termination requests were simulated for educational purposes. Premium Identity Governance automation and Access Reviews were not configured.

## Conclusion

This project demonstrates hands-on experience with enterprise identity lifecycle management, employee access provisioning, departmental access changes, account deprovisioning, and identity governance procedures using Microsoft Entra ID.

**Organization:** CamTech Solutions  
**Project:** Enterprise Identity Governance & Lifecycle Management
