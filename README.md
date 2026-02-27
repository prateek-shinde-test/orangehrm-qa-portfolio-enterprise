# 🧪 QA Portfolio — OrangeHRM HRMS
### Prateek Shinde · Manual + API + Database + Security Tester · 3+ Years · Investment & Internet Banking Domain

[![Testing Types](https://img.shields.io/badge/Testing-Functional%20%7C%20API%20%7C%20DB%20%7C%20Security-blue)]()
[![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Postman%20%7C%20SQL%20%7C%20Burp%20Suite-orange)]()
[![Framework](https://img.shields.io/badge/Security-OWASP%20Top%2010-red)]()
[![Status](https://img.shields.io/badge/UAT%20Phase%201-Signed%20Off-brightgreen)]()
[![Test Cases](https://img.shields.io/badge/Test%20Cases-111%20Total-blueviolet)]()

---

## 📌 What This Portfolio Demonstrates

> This is not a basic "I wrote test cases" portfolio.  
> This is an **enterprise-style QA release package** — the kind produced by QA teams in real banking and HR technology projects.

| Capability | What You'll See |
|---|---|
| ✅ Functional Testing | 50 detailed test cases across 8 modules with real test data & SQL notes |
| ✅ Defect Management | JIRA-style defect log with root cause, resolution type, reopen tracking |
| ✅ Test Reporting | Executive test summary + pass/fail dashboards |

---

## 📁 Portfolio Files

| # | File | What It Shows |
|---|---|---|
| 1 | `1_Defect_Log_Enhanced.xlsx` | 10 defects, JIRA-style lifecycle, defect metrics dashboard |
| 2 | `2_Test_Cases_50_Detailed.xlsx` | 50 TCs across 8 modules — steps, test data, actual results, SQL notes |
| 3 | `3_Test_Execution_Report_Enhanced.xlsx` | Execution tracking, cycle summary, pass/fail by module |
| 4 | `4_Test_Summary_Report_Enhanced.xlsx` | Executive-level summary, metrics, go/no-go recommendation |
| 5 | `5_Portfolio_Index_v3.xlsx` | Release package index + Project Snapshot (executive-ready cover) |

---

## 🏗️ Project Snapshot

```
Application    :  OrangeHRM Open Source Demo Environment (Simulation Project)
Testing Types  :  Functional · API · Database 
Environment    :  QA / Staging — http://demo.orangehrm.com
Test Cycle     :  Regression Cycle 1 · Sprint 3 
Tools          :  Excel · Postman v10 · MySQL Workbench · DBeaver · Burp Suite · JIRA
Modules Tested :  Admin · PIM · Leave · Attendance · Payroll · ESS · Recruitment · Performance
Total TCs      :  50 Functional + 20 API + 15 SQL + 26 Security = 111 checks
Defects        :  10 Logged · 7 Closed · 2 Open · 1 Critical (DFT-007 IDOR — Payslip)
Pass Rate      :  Functional 92% · API 100% · DB 93% · Security 96%
UAT Status     :  ✅ Phase 1 Signed Off · Phase 2 In Progress
```

---

## 🔍 Highlighted Test Scenarios

```
DFT-007 · IDOR Vulnerability · CRITICAL
ESS user can access another employee's payslip by modifying empId in URL.
URL: /viewPayslipList?empId=6  (logged in as emp 5)
Expected: 403 Forbidden
Actual:   Payslip of emp 6 displayed ← Production Blocker
Fix:      Validate empId against session on every request (server-side)
OWASP:    A01 · CWE-639
```

### 🗄️ Database — Duplicate Username Defect
```
DB-014 · Duplicate Username · FAIL
Query: SELECT user_name, COUNT(*) FROM ohrm_user GROUP BY user_name HAVING cnt > 1
Expected: 0 rows
Actual:   1 row — hradmin_test01 duplicated → Linked to DFT-001
```

### 🚀 API — Negative Payload Validation
```
API-TC-019 · Leave Request — Insufficient Balance
POST /leave/leaveRequests
Payload: {"empNumber":5,"leaveTypeId":2,"fromDate":"2024-11-11","toDate":"2024-11-25"}
Expected: 400 — Insufficient leave balance
Actual:   Status 400. Balance limit enforced. ✅
```

---

## 🛠️ Tools & Technologies

| Category | Tool | Purpose |
|---|---|---|
| Test Management | Microsoft Excel | Test cases, defect log, execution tracking |
| API Testing | Postman v10 | REST API validation, collection runner, env variables |
| Database | MySQL Workbench / DBeaver | SQL query execution, data integrity checks |
| Security | Burp Suite Community | CSRF token interception, XSS injection, session analysis |
| Bug Tracking | JIRA (simulated) | Defect lifecycle, root cause, resolution tracking |
| Security Framework | OWASP Top 10 + CWE | Vulnerability classification and remediation mapping |

---

## 🤖 Automation Roadmap *(Next Level — In Progress)*

This portfolio currently demonstrates **manual + backend-aware testing**.  
The next phase transitions to **automation**, starting with the highest-ROI areas:

```
Phase 1 (Q2) — API Automation
  └─ Convert Postman collection → Newman CLI runner
  └─ Integrate with GitHub Actions CI pipeline
  └─ Add Postman monitors for regression

Phase 2 (Q3) — UI Automation
  └─ Selenium WebDriver + Java (TestNG framework)
  └─ Page Object Model (POM) design pattern
  └─ Automate top 15 smoke test cases from this portfolio

Phase 3 (Q4) — Full CI/CD Integration
  └─ Maven build + Surefire reports
  └─ Jenkins pipeline trigger on each PR
  └─ Slack/email notifications on test failure
```

> See `AUTOMATION_ROADMAP.md` for the detailed phase-by-phase plan with timelines.

---

## 📊 Metrics At a Glance

```
┌─────────────────────────────────────────────────────┐
│  Total Test Cases    :  111                         │
│  Functional TC       :   50  (Pass: 46 / Fail: 4)  │
│  API Test Cases      :   20  (Pass: 20 / Fail: 0)  │
│  DB Validation       :   15  (Pass: 14 / Fail: 1)  │
│  Security Checks     :   26  (Pass: 25 / Fail: 1)  │
│                                                     │
│  Total Defects       :   10                         │
│  Critical            :    1  (DFT-007 — OPEN)      │
│  High                :    4  (3 Closed, 1 Open)    │
│  Medium              :    3  (All Closed)           │
│  Low                 :    2  (All Closed)           │
└─────────────────────────────────────────────────────┘
```

---

## 🚀 Why This Portfolio Stands Out

Most QA portfolios show: *"I wrote test cases in Excel."*

This portfolio shows:

- **Backend awareness** — You validate data at the DB layer, not just the UI
- **API competency** — You test endpoints, not just screens
- **SDLC understanding** — You produce release packages, not just test files
- **Defect quality** — Your defects have root cause, impact, and reproduction steps
- **Communication** — Your reports are readable by developers AND management

---

## 📬 Contact

**Prateek Shinde** — Software Test Engineer  
📧 prateekshinde018@gmail.com  
🔗 [LinkedIn]https://www.linkedin.com/in/prateek-shinde-3120413a9/ 
💻 [GitHub]

---

*Portfolio Version: v3.0  · OrangeHRM HRMS UAT Project*
