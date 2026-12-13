# Enterprise Identity Governance & Lifecycle Management

**Organization:** CamTech Solutions  
**Platform:** Microsoft Entra ID Free  
**Project Type:** Identity and Access Management (IAM)  
**Status:** Completed

---

## 1. Project Overview

This project demonstrates practical Identity Governance and Administration (IGA) procedures using Microsoft Entra ID.

The lab simulates an enterprise IT environment where an IAM administrator manages employee onboarding, department transfers, and employee offboarding while maintaining appropriate access controls and least privilege.

## 2. Technologies & Concepts

- Microsoft Entra ID
- Identity Lifecycle Management
- Identity Provisioning & Deprovisioning
- Security Groups
- Role-Based Access Control (RBAC)
- Least Privilege
- Session Revocation
- Access Verification
- Identity Governance & Audit Documentation

---

## 3. Employee Onboarding — JOINER

**Employee:** Nathan Cooper  
**Employee ID:** EMP-1005  
**Department:** Sales  
**Job Title:** Sales Representative

### Tasks Performed
- Created a new employee identity.
- Configured employee department and job title.
- Assigned Sales security group membership.
- Verified account status and access.
- Confirmed no administrative directory roles were assigned.

**Outcome:** Successfully provisioned a new employee identity with appropriate departmental access.

### Screenshots

| Evidence | Screenshot |
|---|---|
| New Employee Account | ![Nathan Account](Screenshots/13-Nathan-New-Employee-Account.png) |
| Sales Group Assignment | ![Nathan Sales](Screenshots/14-Nathan-Sales-Group-Assignment.png) |
| Onboarding Verification | ![Nathan Verification](Screenshots/15-Nathan-Onboarding-Verification.png) |

---

## 4. Department Transfer — MOVER

**Employee:** Robert Taylor  
**Request ID:** MOV-001  
**Department:** Finance → Human Resources  
**New Job Title:** HR Specialist

### Tasks Performed
- Reviewed existing employee access.
- Documented simulated manager approval.
- Updated department and job title.
- Removed outdated Finance group membership.
- Assigned HR security group membership.
- Verified updated access.

**Outcome:** Successfully transitioned employee access to reflect new job responsibilities.

### Screenshots

| Evidence | Screenshot |
|---|---|
| Original Group Membership | ![Original Groups](Screenshots/01-Robert-Original-Groups.png) |
| Original Directory Roles | ![Original Roles](Screenshots/02-Robert-Original-Roles.png) |
| Transfer Approval | ![Transfer Approval](Screenshots/03-Robert-Transfer-Approval.png) |
| Updated Employee Profile | ![Updated Profile](Screenshots/04-Robert-Updated-Profile.png) |
| Finance Access Removed | ![Finance Removed](Screenshots/05-Robert-Finance-Access-Removed.png) |
| HR Access Assigned | ![HR Assigned](Screenshots/06-Robert-HR-Access-Assigned.png) |

---

## 5. Employee Offboarding — LEAVER

**Employee:** David Wilson  
**Request ID:** OFF-001  
**Department:** Information Technology

### Tasks Performed
- Documented simulated termination authorization.
- Disabled employee account.
- Revoked active sign-in sessions.
- Removed IT security group membership.
- Verified account and access status.

**Outcome:** Successfully demonstrated employee offboarding and access revocation procedures.

### Screenshots

| Evidence | Screenshot |
|---|---|
| Termination Approval | ![Termination](Screenshots/07-David-Termination-Approval.png) |
| Account Disabled | ![Disabled](Screenshots/08-David-Account-Disabled.png) |
| Session Revoked | ![Sessions](Screenshots/09-David-Session-Revoked.png) |
| IT Access Removed | ![IT Removed](Screenshots/10-David-IT-Access-Removed.png) |
| Final Offboarding Verification | ![Final Verification](Screenshots/11-David-Final-Offboarding-Verification.png) |

---

## 6. Identity Governance & Audit

Documented employee access changes, simulated authorization records, administrative actions, and final verification results.

### Governance Controls Demonstrated
- Access authorization and change management.
- Least privilege.
- Employee identity lifecycle management.
- Access removal and verification.
- Account deprovisioning.
- Session revocation.
- Administrative accountability.
- Audit documentation.

### Audit Report

![Identity Governance Audit](Screenshots/12-CamTech-Identity-Governance-Audit-Report.png)

---

## 7. Environment & Limitations

This project was completed using Microsoft Entra ID Free.

Manager approvals and HR termination requests were simulated for educational purposes. Premium Identity Governance automation and Access Reviews were not configured.

## 8. Conclusion

This project demonstrates hands-on experience with enterprise identity lifecycle management, employee access provisioning, departmental access changes, account deprovisioning, and identity governance procedures using Microsoft Entra ID.

**Organization:** CamTech Solutions  
**Project:** Enterprise Identity Governance & Lifecycle Management
