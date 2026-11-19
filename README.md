# Finvora ERP — Complete Feature Walkthrough & Visual Documentation

> **Development Notice:** Finvora is currently under **active development**. All screenshots, workflows, and modules shown below represent the current working build of the core double-entry accounting engine, statutory compliance system, multi-company architecture, and inventory tools. Certain AI enhancements and automated integrations are being continuously enhanced.

---

## Executive Overview

- **Product:** Finvora ERP (AI Gold Premium Edition)
- **Architecture:** Next.js 15 App Router, React 19, Tailwind CSS 3.4, Node.js/Express, Double-Entry Accounting Core
- **Total Modules Covered:** 17
- **Total Visual Proofs:** 53 High-Resolution (1920×1080) Populated Screenshots
- **Demo Entity:** Northstar Creative LLP (Complete with 19 Ledgers, 19 Vouchers, Inventory, Assets & Financial Statements)

---

## Table of Contents
1. [1. Authentication & Identity](#1-authentication-identity)
2. [2. Multi-Company Workspace & Lifecycle](#2-multi-company-workspace-lifecycle)
3. [3. Executive KPI Dashboard](#3-executive-kpi-dashboard)
4. [4. Accounting & Groups Architecture](#4-accounting-groups-architecture)
5. [5. Voucher Engine & Transactions](#5-voucher-engine-transactions)
6. [6. Master Ledgers & Audit](#6-master-ledgers-audit)
7. [7. Smart Voucher Numbering](#7-smart-voucher-numbering)
8. [8. Chart of Accounts Tree](#8-chart-of-accounts-tree)
9. [9. Inventory & Manufacturing](#9-inventory-manufacturing)
10. [10. Sales & Accounts Receivable](#10-sales-accounts-receivable)
11. [11. Purchases & Accounts Payable](#11-purchases-accounts-payable)
12. [12. Banking & Cheque Reconciliation](#12-banking-cheque-reconciliation)
13. [13. Statutory Financial Reports & Analytics](#13-statutory-financial-reports-analytics)
14. [14. AI & Workflow Automation](#14-ai-workflow-automation)
15. [15. User Management & Access Control](#15-user-management-access-control)
16. [16. Workspace & Tax Settings](#16-workspace-tax-settings)
17. [17. Advanced Utilities & Tools](#17-advanced-utilities-tools)

---

## 1. Authentication & Identity

*Secure access controls, user registration, and self-serve credential recovery.*

### 1. Secure Sign-In Portal

![Secure Sign-In Portal](./01_Authentication/01_Login_Page.png)

**Description:** Provides dual-mode authentication supporting traditional email & password as well as one-click Google OAuth 2.0. Protected with brute-force rate limiters and HTTP-only session cookies.

> **Status:** `Active Development — Google OAuth & Local JWT Engine Operational`

---

### 2. User Registration & Account Creation

![User Registration & Account Creation](./01_Authentication/02_Signup_Page.png)

**Description:** Self-serve registration screen where new organization owners can provision credentials, initiate email verification, and set up user profiles.

> **Status:** `Active Development — Email OTP verification integrated via Resend`

---

### 3. Credential Recovery & Password Reset

![Credential Recovery & Password Reset](./01_Authentication/03_Forgot_Password_Screen.png)

**Description:** Automated password recovery utilizing time-sensitive 6-digit email OTPs to verify user ownership before resetting access credentials.

> **Status:** `Active Development — Fully functional OTP flow`

---

## 2. Multi-Company Workspace & Lifecycle

*Complete multi-entity management with independent books, financial years, and archives.*

### 1. Companies Directory & Workspace Switcher

![Companies Directory & Workspace Switcher](./02_Company_Setup/01_Companies_Directory.png)

**Description:** Central gateway displaying all registered entities with their active financial year, base currency, and quick workspace access.

> **Status:** `Active Development — Multi-entity context switching supported`

---

### 2. Create Company Onboarding Wizard

![Create Company Onboarding Wizard](./02_Company_Setup/02_Create_Company_Wizard.png)

**Description:** Multi-step onboarding form collecting company details, statutory GSTIN, PAN, base currency (INR, USD, EUR, etc.), and financial year start date.

> **Status:** `Active Development — Automated ledger group and default account provisioning`

---

### 3. Archived Companies Lifecycle Manager

![Archived Companies Lifecycle Manager](./02_Company_Setup/03_Archived_Companies.png)

**Description:** Soft-deletion protection allowing companies to be archived, restored with one click, or permanently purged with cascade safeguards.

> **Status:** `Active Development — Soft-deletion lifecycle fully functional`

---

## 3. Executive KPI Dashboard

*High-level financial overview, real-time KPI metrics, and liquidity trackers.*

### 1. Executive Financial Dashboard

![Executive Financial Dashboard](./03_Dashboard/01_Executive_KPI_Dashboard.png)

**Description:** Live KPI stat cards tracking Total Revenue, Operating Expenses, Net Profit Margin, and Liquid Cash balance with monthly trend graphs.

> **Status:** `Active Development — Real-time double-entry calculations`

---

### 2. Cash & Bank Balance Tracker

![Cash & Bank Balance Tracker](./03_Dashboard/02_Cash_and_Bank_Summary.png)

**Description:** Liquidity cards detailing Bank Accounts and Cash-in-Hand balances alongside a live chronological activity feed of posted vouchers.

> **Status:** `Active Development — Instant balance updates on voucher posting`

---

## 4. Accounting & Groups Architecture

*Standard double-entry classification rules and hierarchical ledger grouping.*

### 1. Double-Entry Ledger Groups Hierarchy

![Double-Entry Ledger Groups Hierarchy](./04_Accounting/01_Ledger_Groups_Hierarchy.png)

**Description:** Structured classification tree organizing accounts into primary categories: Assets, Liabilities, Income, and Expenses, with sub-group nesting.

> **Status:** `Active Development — Tally-compatible standard group architecture`

---

## 5. Voucher Engine & Transactions

*Double-entry transaction lifecycle, voucher entry forms, smart Excel import, and recurring templates.*

### 1. Master Voucher Register

![Master Voucher Register](./05_Vouchers/01_Vouchers_Registry_All.png)

**Description:** Comprehensive register of all posted accounting vouchers with type filter pills (Sales, Purchase, Payment, Receipt, Journal, Contra) and search.

> **Status:** `Active Development — Filtering, sorting, and pagination supported`

---

### 2. Double-Entry Voucher Posting Interface

![Double-Entry Voucher Posting Interface](./05_Vouchers/02_Voucher_Entry_Form_Overview.png)

**Description:** Interactive voucher entry form enforcing debit/credit parity, automated voucher sequence numbering, party selection, and item lines.

> **Status:** `Active Development — Real-time validation and balance enforcement`

---

### 3. Smart Voucher Import & Batch Ingestion

![Smart Voucher Import & Batch Ingestion](./05_Vouchers/04_Smart_Voucher_Import.png)

**Description:** Automated voucher import tool supporting spreadsheet ingestion with intelligent ledger mapping and validation preview.

> **Status:** `Active Development — Multi-format batch import`

---

### 4. Voucher Trash & Recycle Bin

![Voucher Trash & Recycle Bin](./05_Vouchers/05_Voucher_Trash_Panel.png)

**Description:** Audit-safe soft deletion repository allowing accidental voucher deletions to be reviewed and restored without data corruption.

> **Status:** `Active Development — Soft-delete and audit trail tracking active`

---

### 5. Recurring Voucher Automation

![Recurring Voucher Automation](./05_Vouchers/06_Recurring_Vouchers_Automation.png)

**Description:** Standing transaction templates with automated execution schedules, frequency controls (daily, monthly, quarterly), and next-run alerts.

> **Status:** `Active Development — Scheduled voucher generation engine`

---

## 6. Master Ledgers & Audit

*Directory of all debit and credit accounts, opening balances, and anomaly audits.*

### 1. Ledger Accounts Directory

![Ledger Accounts Directory](./06_Ledgers/01_Ledger_Directory_Table.png)

**Description:** Master ledger catalog detailing account names, parent groups, opening balances, and live calculated closing balances.

> **Status:** `Active Development — Quick search and inline ledger inspection`

---

### 2. Ledger Anomaly & Duplicate Audit

![Ledger Anomaly & Duplicate Audit](./06_Ledgers/03_Ledger_Duplicates_Audit.png)

**Description:** Automated health check highlighting duplicate names, missing GSTINs, or unassigned groups to maintain clean accounting books.

> **Status:** `Active Development — Automated ledger hygiene scanner`

---

## 7. Smart Voucher Numbering

*Rule-based statutory auto-numbering, prefixing, and suffix rules.*

### 1. Smart Voucher Numbering Sequences

![Smart Voucher Numbering Sequences](./07_Smart_Numbering/01_Smart_Voucher_Sequences.png)

**Description:** Configurable numbering rules for each voucher type (Sales, Purchase, Payment, etc.) supporting custom prefixes (e.g. INV-2026-), suffixes, and padding.

> **Status:** `Active Development — Statutory sequential numbering engine`

---

## 8. Chart of Accounts Tree

*Interactive hierarchical visualization of organization accounts.*

### 1. Interactive Chart of Accounts

![Interactive Chart of Accounts](./08_Chart_of_Accounts/01_Chart_of_Accounts_Hierarchy.png)

**Description:** Expandable tree view displaying all ledgers nested under their respective groups with aggregated balances for fast structural review.

> **Status:** `Active Development — Drill-down account navigation`

---

## 9. Inventory & Manufacturing

*Stock item management, Bill of Materials (BoM), multi-godown storage, and production journals.*

### 1. Stock Items Master Register

![Stock Items Master Register](./09_Inventory/01_Stock_Items_Register.png)

**Description:** Inventory catalog showing item SKUs, units of measure (UOM), HSN/SAC codes, current stock levels, and total valuation.

> **Status:** `Active Development — Real-time inventory quantity calculation`

---

### 2. Bill of Materials (BoM) Product Recipes

![Bill of Materials (BoM) Product Recipes](./09_Inventory/02_Bill_of_Materials_BoM.png)

**Description:** Manufacturing recipe builder defining raw material inputs, component ratios, and finished product yields.

> **Status:** `Active Development — Multi-component assembly formulas`

---

### 3. Manufacturing & Assembly Journal Entry

![Manufacturing & Assembly Journal Entry](./09_Inventory/03_Manufacturing_Production_Journals.png)

**Description:** Production journal runner that automatically consumes raw material inventory and logs newly manufactured finished goods.

> **Status:** `Active Development — Dual inventory-and-accounting postings`

---

### 4. Godowns (Warehouses) & Stock Categories

![Godowns (Warehouses) & Stock Categories](./09_Inventory/04_Categories_and_Godowns_Setup.png)

**Description:** Multi-location warehouse setup allowing stock transfers and location-specific balance tracking.

> **Status:** `Active Development — Multi-godown tracking active`

---

## 10. Sales & Accounts Receivable

*Customer invoicing, sales ledger accounting, and receivable registers.*

### 1. Sales Invoice Voucher Form

![Sales Invoice Voucher Form](./10_Sales/01_Sales_Voucher_Entry_Form.png)

**Description:** Dedicated sales entry screen with debtor ledger selection, itemized lines, GST calculation, and automatic posting to Sales and Sundry Debtors.

> **Status:** `Active Development — Double-entry posting with tax calculation`

---

### 2. Sales Invoices Log & Receivables

![Sales Invoices Log & Receivables](./10_Sales/02_Sales_Invoices_Register.png)

**Description:** Filtered register showing all issued customer sales invoices, status, total amounts, and payment tracking.

> **Status:** `Active Development — Invoice register with print support`

---

## 11. Purchases & Accounts Payable

*Vendor bill recording, procurement logging, and accounts payable registers.*

### 1. Purchase Bill Voucher Form

![Purchase Bill Voucher Form](./11_Purchases/01_Purchase_Voucher_Entry_Form.png)

**Description:** Vendor bill entry interface supporting input tax credit (ITC) allocations, supplier reference numbers, and payable postings.

> **Status:** `Active Development — Input GST split and ledger allocations`

---

### 2. Purchase Register & Vendor Payables

![Purchase Register & Vendor Payables](./11_Purchases/02_Purchase_Bills_Register.png)

**Description:** Chronological log of all recorded purchase vouchers with payment status and vendor balance adjustments.

> **Status:** `Active Development — Vendor balance tracking`

---

## 12. Banking & Cheque Reconciliation

*Bank reconciliation, statement matching, and physical cheque instrument registers.*

### 1. Bank Reconciliation Workspace

![Bank Reconciliation Workspace](./12_Banking/01_Bank_Reconciliation_Dashboard.png)

**Description:** Side-by-side reconciliation workspace comparing company book balances against bank statement transactions with auto-match features.

> **Status:** `Active Development — Automated transaction matching`

---

### 2. Cheque Register & Instrument Tracking

![Cheque Register & Instrument Tracking](./12_Banking/03_Cheque_Register_Overview.png)

**Description:** Lifecycle management for cheques tracking Cheques Issued, Received, Cleared, Post-Dated, and Bounced.

> **Status:** `Active Development — Instrument status tracking`

---

## 13. Statutory Financial Reports & Analytics

*Comprehensive financial statements including P&L, Balance Sheet, Trial Balance, Cash Flow, and Aging.*

### 1. Statutory Profit & Loss Statement

![Statutory Profit & Loss Statement](./13_Reports/01_Profit_and_Loss_Statement.png)

**Description:** Detailed income statement breaking down Sales, Direct Expenses, Gross Profit, Indirect Expenses, and Net Profit Margin.

> **Status:** `Active Development — Real-time recalculation from posted vouchers`

---

### 2. Statutory Balance Sheet

![Statutory Balance Sheet](./13_Reports/02_Balance_Sheet.png)

**Description:** Complete financial position statement detailing Assets (Fixed, Current, Bank) and Liabilities (Capital, Loans, Sundry Creditors).

> **Status:** `Active Development — Mathematical parity verified`

---

### 3. Trial Balance Report

![Trial Balance Report](./13_Reports/03_Trial_Balance_Report.png)

**Description:** Verification report compiling debit and credit totals across all ledger accounts to guarantee balanced double-entry books.

> **Status:** `Active Development — Instant aggregation`

---

### 4. Account-Wise Ledger Statement

![Account-Wise Ledger Statement](./13_Reports/04_Ledger_Statement_Report.png)

**Description:** Itemized transaction statement for any selected ledger showing date, voucher type, debit/credit entries, and running closing balance.

> **Status:** `Active Development — Date range filtering and PDF/Excel export`

---

### 5. Cash Flow Statement (Direct/Indirect)

![Cash Flow Statement (Direct/Indirect)](./13_Reports/06_Cash_Flow_Statement.png)

**Description:** Liquidity analysis classifying cash inflows and outflows into Operating, Investing, and Financing activities.

> **Status:** `Active Development — Multi-activity cash flow tracking`

---

### 6. AR & AP Overdue Aging Analysis

![AR & AP Overdue Aging Analysis](./13_Reports/07_Accounts_Receivable_Payable_Aging.png)

**Description:** Aging bracket analysis categorizing pending receivables and payables into 0-30, 31-60, 61-90, and 90+ days overdue.

> **Status:** `Active Development — Aging bracket calculation`

---

### 7. Outstanding Bills Settlement Tracking

![Outstanding Bills Settlement Tracking](./13_Reports/08_Outstanding_Bills_Receivables_Payables.png)

**Description:** Bill-by-bill pending invoice list showing pending balances, due dates, and settlement progress.

> **Status:** `Active Development — Bill-by-bill settlement active`

---

## 14. AI & Workflow Automation

*Intelligent document processing, automated approvals, and threshold policies.*

### 1. Automated Approval Matrix & Financial Policies

![Automated Approval Matrix & Financial Policies](./14_AI_Features/01_Approval_Matrix_and_Policy_Rules.png)

**Description:** Rule-based financial control engine establishing multi-tier approval thresholds for high-value vouchers before they can post to the ledger.

> **Status:** `Active Development — Tiered approval workflows`

---

### 2. AI Smart Invoice OCR Extraction

![AI Smart Invoice OCR Extraction](./14_AI_Features/02_AI_Smart_Invoice_OCR_Processing.png)

**Description:** Document extraction engine that analyzes uploaded invoice PDFs and images, automatically parsing amounts, dates, vendor names, and line items.

> **Status:** `Active Development — OCR engine integration in progress`

---

## 15. User Management & Access Control

*Organization member management, role assignments, and granular permission matrices.*

### 1. Organization Members Directory

![Organization Members Directory](./15_User_Management/01_Users_and_Members_Directory.png)

**Description:** User management panel listing active members, pending invitations, assigned roles (Owner, Admin, Accountant, Viewer), and last login timestamps.

> **Status:** `Active Development — Team invites and role mapping`

---

### 2. Granular Permissions Matrix

![Granular Permissions Matrix](./15_User_Management/02_Role_Permissions_Matrix.png)

**Description:** Fine-grained security matrix defining permissions for managing vouchers, viewing financial reports, editing ledgers, and changing company settings.

> **Status:** `Active Development — RBAC enforcement across API routes`

---

## 16. Workspace & Tax Settings

*Entity configuration, statutory tax parameters, user profiles, and FY settings.*

### 1. User Profile & Security Settings

![User Profile & Security Settings](./16_Settings/01_User_Profile_Settings.png)

**Description:** Personal preferences panel for updating name, contact email, avatar image, and account password.

> **Status:** `Active Development — Profile editing and credential updates`

---

### 2. Company Profile & General Settings

![Company Profile & General Settings](./16_Settings/02_Company_Workspace_Settings.png)

**Description:** Organization metadata configuration including statutory PAN, legal name, registered address, and default payment terms.

> **Status:** `Active Development — Company metadata configuration`

---

### 3. Statutory Tax & GST Configuration

![Statutory Tax & GST Configuration](./16_Settings/03_Tax_and_GST_Configuration.png)

**Description:** Statutory tax parameters configuring GSTIN, HSN summary requirements, CGST/SGST/IGST mapping, and state compliance.

> **Status:** `Active Development — Indian statutory GST compliance engine`

---

## 17. Advanced Utilities & Tools

*Cost centers, fixed assets, depreciation, audit trail, Tally migration, and keyboard navigation.*

### 1. Hierarchical Cost Centers

![Hierarchical Cost Centers](./17_Other_Features/01_Hierarchical_Cost_Centers.png)

**Description:** Cost center structure for tracking departmental, project, and branch expenses independently from general ledger accounts.

> **Status:** `Active Development — Multi-tier cost allocation active`

---

### 2. Fixed Assets Register

![Fixed Assets Register](./17_Other_Features/02_Fixed_Assets_Register.png)

**Description:** Asset register recording asset categories, purchase dates, original cost, useful life, and net book value.

> **Status:** `Active Development — Fixed asset registry active`

---

### 3. Automated Depreciation Runner

![Automated Depreciation Runner](./17_Other_Features/03_Depreciation_Runner_Modal.png)

**Description:** Automated calculation tool calculating SLM/WDV depreciation across all registered assets and automatically posting the journal entries.

> **Status:** `Active Development — Depreciation calculation and posting engine`

---

### 4. Fiscal Budgets & Spend Variance Analysis

![Fiscal Budgets & Spend Variance Analysis](./17_Other_Features/04_Budgets_and_Variance_Analysis.png)

**Description:** Budgeting engine establishing department/account spend limits and tracking real-time actual vs budget variance.

> **Status:** `Active Development — Budget variance reporting`

---

### 5. GST Reconciliation (GSTR-2B vs Books)

![GST Reconciliation (GSTR-2B vs Books)](./17_Other_Features/05_GST_Reconciliation_GSTR2B_vs_Books.png)

**Description:** Statutory GST reconciliation tool comparing imported GSTR-2B portal data against inward purchase bills to identify tax mismatches.

> **Status:** `Active Development — GSTR-2B automated matching`

---

### 6. MCA Compliant Immutable Audit Trail

![MCA Compliant Immutable Audit Trail](./17_Other_Features/06_MCA_Compliant_Audit_Trail.png)

**Description:** Statutory audit trail recording timestamped logs of every ledger modification, voucher edit, and user action to meet corporate governance requirements.

> **Status:** `Active Development — MCA compliance log active`

---

### 7. Tally XML & Excel Full Backup Migration Tool

![Tally XML & Excel Full Backup Migration Tool](./17_Other_Features/07_Tally_XML_Excel_Migration_Tool.png)

**Description:** One-click migration utility importing existing Tally ERP 9 and Tally Prime backup files directly into Finvora.

> **Status:** `Active Development — Tally XML parsing and ledger mapping`

---

### 8. Bulk Master & Ledger CSV Importer

![Bulk Master & Ledger CSV Importer](./17_Other_Features/08_Bulk_CSV_Importer.png)

**Description:** High-speed batch import utility for uploading thousands of ledger accounts and opening balances from CSV templates.

> **Status:** `Active Development — Bulk CSV processing engine`

---

### 9. Universal Command Palette (Ctrl + K)

![Universal Command Palette (Ctrl + K)](./17_Other_Features/09_Command_Palette_Navigation.png)

**Description:** Power-user navigation tool providing instant search and keyboard shortcuts to jump to any screen, voucher, or report.

> **Status:** `Active Development — Global shortcut palette`

---

### 10. Tally-Compatible Keyboard Shortcuts Overlay

![Tally-Compatible Keyboard Shortcuts Overlay](./17_Other_Features/10_Keyboard_Shortcuts_CheatSheet.png)

**Description:** In-app quick reference cheat sheet displaying all Tally-compatible keyboard hotkeys (Alt+F3, F2, F4-F9) for 10-key accounting workflows.

> **Status:** `Active Development — Full keyboard navigation support`

---

### 11. Administrative Email Audit Logs

![Administrative Email Audit Logs](./17_Other_Features/11_Admin_Email_Audit_Logs.png)

**Description:** Platform administration log showing all outbound OTP, verification, and transactional emails with delivery statuses.

> **Status:** `Active Development — System email delivery auditing`

---


## Development & Contribution Status

Finvora is actively being developed and refined. For inquiries, technical audits, or licensing discussions, please refer to the official repository.

*Documentation compiled and verified on November 19, 2026.*
