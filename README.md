# 🔑 Access Controls Incident Analysis — Former Employee Threat

An investigation into an authentication and authorization incident involving a former employee who retained admin-level access after leaving the company. Completed as part of the Google Cybersecurity Professional Certificate.

## 📖 Project Overview

Analyzed a security incident where a **former employee** used their still-active admin account to access company systems. Investigated the threat, identified authorization failures, and provided actionable recommendations to prevent similar incidents. Also identified additional systemic issues, including data inconsistencies in employee records.

## 🎯 Incident Details

### 👤 Threat Actor Identified
- **Name:** Robert Taylor Jr.
- **Status:** Former employee (account should have been deactivated)
- **Incident Time:** `08:27:59 AM`
- **Source IP Address:** `152.207.255.255`

## 🔍 Authorization Issues Identified

### 🚨 Issue 1: Active Admin Account After Termination
- Robert Taylor Jr. had **admin-level access** at the time of the incident
- His account was never deactivated after leaving the company
- He was able to execute **admin-level commands** despite no longer being employed

### 🚨 Issue 2: Excessive Admin Privileges Across the Organization
- **Every employee** in the organization had admin-level access
- This violates the **Principle of Least Privilege**
- Massively increases the attack surface for both insider and external threats

### 🚨 Issue 3: Persistent Access for Departed Employees
- Multiple former employees still had active accounts
- Admin privileges were never revoked upon separation
- Each account represents an ongoing security risk

### 🚨 Issue 4: Data Integrity Concerns
- Found inconsistent dates in employee records
- Example: One employee's records showed a **start date of November 2020 and an end date of January 2020** — a logical impossibility
- This suggests broader problems with employee lifecycle data management

## 💡 Recommendations

### 🔐 1. Enforce the Principle of Least Privilege
- **NOT every employee** should have admin-level access
- Only a **small, approved group** of IT/security personnel should have admin commands
- Assign role-based access aligned to job responsibilities

### 🚫 2. Immediate Account Deactivation Upon Separation
- **Terminate accounts immediately** when an employee leaves the company
- Include this step in the offboarding checklist
- Automate account deactivation through HR/IT integration where possible

### 🎯 3. Revoke Admin Roles From All Former Employees
- Audit all active accounts and identify those belonging to former employees
- **Close those accounts** and revoke all associated roles
- Perform this audit regularly (monthly or quarterly)

### 📊 4. Fix Data Integrity Issues in Employee Records
- Investigate the source of inconsistent employment dates
- Implement **input validation** to prevent illogical entries (end date before start date)
- Regularly audit employee record data for accuracy

### 🛡️ 5. Additional Security Enhancements
- **Multi-Factor Authentication (MFA)** for all admin accounts
- **Access review cycles** — periodic review of who has what access
- **Alerting** on admin actions performed by rarely-active accounts
- **Just-In-Time (JIT) access** — grant admin rights only when needed, for limited time

## 🛠️ Skills Demonstrated

- **Access Control Analysis** (Authentication & Authorization)
- **Insider Threat Investigation** (former employee scenario)
- **IP Address & Timestamp Analysis**
- **Log Review**
- **Data Integrity Auditing** (caught date inconsistencies)
- **Principle of Least Privilege** application
- **Offboarding Security** understanding
- **Professional Recommendation Writing**

## 💡 Key Concepts Applied

- **Authentication** — verifying WHO the user is (login credentials)
- **Authorization** — determining WHAT the user is allowed to do (permissions)
- **Principle of Least Privilege** — grant only the minimum access needed
- **Insider Threat** — attacks from current or former employees
- **Offboarding Process** — the security-critical steps taken when someone leaves
- **Account Lifecycle Management** — creating, modifying, and deactivating accounts throughout an employee's tenure
- **Just-In-Time (JIT) Access** — temporary elevated permissions granted only when needed

## 🎓 Lessons Learned

- **Offboarding is a security event** — accounts must be closed immediately when someone leaves
- **Admin access should be rare** — most employees don't need it
- **Data quality matters** — bad data (like impossible dates) can hide real issues
- **Attention to detail catches anomalies** — the small date inconsistency revealed a bigger problem
- **Persistent access is a critical vulnerability** — every unused active account is a potential threat vector
- **Access reviews should be routine** — not just after an incident

## 🛡️ Real-World Applications

The skills applied here are directly used in SOC/GRC roles:

- 🔍 **Investigating suspicious login activity** from unusual sources
- 🧾 **Correlating user accounts with employment status**
- 🚨 **Detecting unauthorized privilege escalations**
- 📋 **Auditing access permissions across an organization**
- 📝 **Writing formal incident reports with recommendations**
- 🎯 **Advising on identity and access management (IAM) improvements**

## 📚 Certificate Context

This project was completed as part of the **Google Cybersecurity Professional Certificate** on Coursera, demonstrating practical application of access control analysis, insider threat investigation, and identity management principles in a simulated enterprise scenario.

## 👤 Author

**Yorgo Albitar**
Cybersecurity Student | Aspiring SOC Analyst
📧 Email: Yorgobitar59@gmail.com
🔗 GitHub: https://github.com/Yorgo-Albitar
