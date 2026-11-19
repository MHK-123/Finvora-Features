# Finvora — Feature Documentation Index

This index catalogs the entire visual product walkthrough of the **Finvora ERP & Accounting Platform**. Every module, interface, and key workflow has been captured in high resolution (1920×1080) with populated demo data.

---

## Summary Metrics

- **Total Documented Modules:** 17
- **Total Captured Screenshots:** 53
- **Primary Test Organization:** Northstar Creative LLP (Full Double-Entry Accounting Masters, Vouchers & Ledgers)
- **Standard Viewport:** 1920 × 1080 Full HD

---

## 01. Authentication & Security
*Portal access, registration, and credential recovery flows.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Sign In Portal** | [`01_Login_Page.png`](./01_Authentication/01_Login_Page.png) | Secure credential authentication supporting email/password and Google OAuth 2.0. |
| 02 | **Sign Up Portal** | [`02_Signup_Page.png`](./01_Authentication/02_Signup_Page.png) | Self-serve user registration and organization onboarding interface. |
| 03 | **Forgot Password** | [`03_Forgot_Password_Screen.png`](./01_Authentication/03_Forgot_Password_Screen.png) | Secure email OTP-based password reset and account recovery workflow. |

---

## 02. Company Workspace & Lifecycle
*Multi-entity management, company switcher, onboarding wizard, and archive lifecycle.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Companies Directory** | [`01_Companies_Directory.png`](./02_Company_Setup/01_Companies_Directory.png) | Multi-company switcher displaying registered entities, financial years, and currency. |
| 02 | **Create Company Wizard** | [`02_Create_Company_Wizard.png`](./02_Company_Setup/02_Create_Company_Wizard.png) | Comprehensive company setup wizard (GSTIN, PAN, FY start, currency, and address). |
| 03 | **Archived Companies** | [`03_Archived_Companies.png`](./02_Company_Setup/03_Archived_Companies.png) | Soft-deletion lifecycle management with one-click restore and permanent purge safeguards. |

---

## 03. Executive Dashboard
*Real-time executive metrics, KPI cards, and financial health monitoring.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **KPI Dashboard** | [`01_Executive_KPI_Dashboard.png`](./03_Dashboard/01_Executive_KPI_Dashboard.png) | Executive stat cards (Revenue, Expenses, Net Profit, Cash Balance) and trends. |
| 02 | **Cash & Bank Summary** | [`02_Cash_and_Bank_Summary.png`](./03_Dashboard/02_Cash_and_Bank_Summary.png) | Real-time liquidity tracker, bank balances, and chronological activity feed. |

---

## 04. Accounting & Groups Architecture
*Double-entry classification rules and hierarchical ledger groupings.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Groups Hierarchy** | [`01_Ledger_Groups_Hierarchy.png`](./04_Accounting/01_Ledger_Groups_Hierarchy.png) | Interactive group tree classifying accounts into Assets, Liabilities, Income, Expenses. |

---

## 05. Voucher Engine & Transactions
*Double-entry transaction lifecycle, entry forms, smart import, and recurring schedules.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Vouchers Register** | [`01_Vouchers_Registry_All.png`](./05_Vouchers/01_Vouchers_Registry_All.png) | Complete voucher log with filter pills (Sales, Purchase, Payment, Receipt, Journal). |
| 02 | **Voucher Form** | [`02_Voucher_Entry_Form_Overview.png`](./05_Vouchers/02_Voucher_Entry_Form_Overview.png) | Double-entry voucher posting form with party selection, amount, narration, and auto-balancing. |
| 03 | **Smart Voucher Import** | [`04_Smart_Voucher_Import.png`](./05_Vouchers/04_Smart_Voucher_Import.png) | Batch voucher ingestion engine supporting Excel, CSV, and automated invoice mapping. |
| 04 | **Voucher Trash Panel** | [`05_Voucher_Trash_Panel.png`](./05_Vouchers/05_Voucher_Trash_Panel.png) | Recycle bin protecting against accidental deletions with instant recovery capabilities. |
| 05 | **Recurring Vouchers** | [`06_Recurring_Vouchers_Automation.png`](./05_Vouchers/06_Recurring_Vouchers_Automation.png) | Automated standing voucher templates with customizable intervals and execution rules. |

---

## 06. Ledgers & Chart of Accounts
*Master ledger registry, duplicate audits, and account profiles.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Ledger Directory** | [`01_Ledger_Directory_Table.png`](./06_Ledgers/01_Ledger_Directory_Table.png) | Comprehensive ledger table showing account names, groups, and real-time closing balances. |
| 02 | **Duplicates Audit** | [`03_Ledger_Duplicates_Audit.png`](./06_Ledgers/03_Ledger_Duplicates_Audit.png) | Algorithmic audit screen highlighting duplicate or anomalous ledger masters. |

---

## 07. Smart Voucher Numbering
*Statutory numbering rules and automated sequence customization.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Voucher Sequences** | [`01_Smart_Voucher_Sequences.png`](./07_Smart_Numbering/01_Smart_Voucher_Sequences.png) | Rule-based voucher numbering configurations with prefix, suffix, and auto-increment padding. |

---

## 08. Chart of Accounts
*Interactive account tree visualization.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Chart of Accounts** | [`01_Chart_of_Accounts_Hierarchy.png`](./08_Chart_of_Accounts/01_Chart_of_Accounts_Hierarchy.png) | Expandable hierarchical view of the chart of accounts reflecting live financial balances. |

---

## 09. Inventory & Manufacturing
*Multi-godown stock management, valuation, and Bill of Materials.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Stock Items** | [`01_Stock_Items_Register.png`](./09_Inventory/01_Stock_Items_Register.png) | Inventory registry displaying stock quantities, units of measure, HSN/SAC, and valuation. |
| 02 | **Bill of Materials** | [`02_Bill_of_Materials_BoM.png`](./09_Inventory/02_Bill_of_Materials_BoM.png) | Production recipes defining component items, quantities, and manufacturing formulas. |
| 03 | **Manufacturing Journals** | [`03_Manufacturing_Production_Journals.png`](./09_Inventory/03_Manufacturing_Production_Journals.png) | Assembly execution interface that consumes raw materials and increments finished goods. |
| 04 | **Godowns & Categories** | [`04_Categories_and_Godowns_Setup.png`](./09_Inventory/04_Categories_and_Godowns_Setup.png) | Multi-warehouse location hierarchy and stock classification settings. |

---

## 10. Sales & Accounts Receivable
*Sales invoicing, customer ledgers, and revenue logging.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Sales Voucher Form** | [`01_Sales_Voucher_Entry_Form.png`](./10_Sales/01_Sales_Voucher_Entry_Form.png) | Specialized sales voucher entry form with customer mapping and tax splits. |
| 02 | **Sales Invoices Register** | [`02_Sales_Invoices_Register.png`](./10_Sales/02_Sales_Invoices_Register.png) | Filtered sales register tracking all customer invoices and outstanding receivables. |

---

## 11. Purchases & Accounts Payable
*Vendor bill logging, procurement vouchers, and asset acquisition.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Purchase Voucher Form** | [`01_Purchase_Voucher_Entry_Form.png`](./11_Purchases/01_Purchase_Voucher_Entry_Form.png) | Vendor bill entry form with cost allocation and statutory input tax credits. |
| 02 | **Purchase Bills Register** | [`02_Purchase_Bills_Register.png`](./11_Purchases/02_Purchase_Bills_Register.png) | Chronological purchase register tracking accounts payable and vendor balances. |

---

## 12. Banking & Cheque Management
*Bank reconciliation, statement matching, and cheque instruments.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Bank Reconciliation** | [`01_Bank_Reconciliation_Dashboard.png`](./12_Banking/01_Bank_Reconciliation_Dashboard.png) | Bank statement vs company ledger reconciliation workspace. |
| 02 | **Cheque Register** | [`03_Cheque_Register_Overview.png`](./12_Banking/03_Cheque_Register_Overview.png) | Lifecycle tracking for cheques in hand, issued, cleared, post-dated, and bounced. |

---

## 13. Financial Reports & Analytics
*Comprehensive statutory statements and managerial financial reports.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Profit & Loss** | [`01_Profit_and_Loss_Statement.png`](./13_Reports/01_Profit_and_Loss_Statement.png) | Statutory P&L report with Trading Account, Gross Profit, Indirect Expenses, and Net Profit. |
| 02 | **Balance Sheet** | [`02_Balance_Sheet.png`](./13_Reports/02_Balance_Sheet.png) | Balanced balance sheet detailing Assets, Liabilities, Reserves, and Net Worth. |
| 03 | **Trial Balance** | [`03_Trial_Balance_Report.png`](./13_Reports/03_Trial_Balance_Report.png) | Comprehensive trial balance confirming double-entry mathematical debit/credit parity. |
| 04 | **Ledger Statement** | [`04_Ledger_Statement_Report.png`](./13_Reports/04_Ledger_Statement_Report.png) | Detailed running balance statement for individual accounts over selected dates. |
| 05 | **Cash Flow Statement** | [`06_Cash_Flow_Statement.png`](./13_Reports/06_Cash_Flow_Statement.png) | Structured cash flow analysis categorized into Operating, Investing, and Financing flows. |
| 06 | **Aging Analysis** | [`07_Accounts_Receivable_Payable_Aging.png`](./13_Reports/07_Accounts_Receivable_Payable_Aging.png) | AR and AP overdue analysis categorized into 0-30, 31-60, 61-90, and 90+ day aging buckets. |
| 07 | **Outstanding Bills** | [`08_Outstanding_Bills_Receivables_Payables.png`](./13_Reports/08_Outstanding_Bills_Receivables_Payables.png) | Bill-by-bill pending receivables and payables settlement report. |

---

## 14. AI & Workflow Automation
*Automated approvals, verification rules, and intelligent document extraction.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Approval Matrix** | [`01_Approval_Matrix_and_Policy_Rules.png`](./14_AI_Features/01_Approval_Matrix_and_Policy_Rules.png) | Multi-tier threshold approval rules preventing unauthorized high-value transactions. |
| 02 | **AI Smart OCR** | [`02_AI_Smart_Invoice_OCR_Processing.png`](./14_AI_Features/02_AI_Smart_Invoice_OCR_Processing.png) | Automated invoice processing converting documents into structured voucher drafts. |

---

## 15. User Management & Permissions
*Role-based access control, user directory, and granular feature authorization.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Members Directory** | [`01_Users_and_Members_Directory.png`](./15_User_Management/01_Users_and_Members_Directory.png) | Organization member directory showing active users, invitations, and assigned roles. |
| 02 | **Permissions Matrix** | [`02_Role_Permissions_Matrix.png`](./15_User_Management/02_Role_Permissions_Matrix.png) | Granular permission settings governing vouchers, reports, ledger edits, and admin duties. |

---

## 16. Workspace Settings
*Entity profile, financial years, tax compliance, and user customization.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **User Profile** | [`01_User_Profile_Settings.png`](./16_Settings/01_User_Profile_Settings.png) | Personal user account preferences, password changes, and contact information. |
| 02 | **Company Profile** | [`02_Company_Workspace_Settings.png`](./16_Settings/02_Company_Workspace_Settings.png) | Workspace settings, tax identifiers, base currency, and company address. |
| 03 | **GST Configuration** | [`03_Tax_and_GST_Configuration.png`](./16_Settings/03_Tax_and_GST_Configuration.png) | Statutory GST rates, tax accounts, and state compliance settings. |

---

## 17. Advanced Features & Utilities
*Fixed assets, depreciation engine, budgets, audit trail, migration, and keyboard navigation.*

| # | Screenshot | File Path | Feature Description |
|---|---|---|---|
| 01 | **Cost Centers** | [`01_Hierarchical_Cost_Centers.png`](./17_Other_Features/01_Hierarchical_Cost_Centers.png) | Multi-level cost center tree for project, branch, and departmental accounting. |
| 02 | **Fixed Assets Register** | [`02_Fixed_Assets_Register.png`](./17_Other_Features/02_Fixed_Assets_Register.png) | Fixed asset registry detailing gross block, accumulated depreciation, and net book value. |
| 03 | **Depreciation Runner** | [`03_Depreciation_Runner_Modal.png`](./17_Other_Features/03_Depreciation_Runner_Modal.png) | Automated depreciation execution runner calculating SLM/WDV entries with auto-posting. |
| 04 | **Budgets & Variance** | [`04_Budgets_and_Variance_Analysis.png`](./17_Other_Features/04_Budgets_and_Variance_Analysis.png) | Fiscal budget tracking comparing budgeted allocations against actual expense ledger posts. |
| 05 | **GST Reconciliation** | [`05_GST_Reconciliation_GSTR2B_vs_Books.png`](./17_Other_Features/05_GST_Reconciliation_GSTR2B_vs_Books.png) | GSTR-2B vs Purchase Register invoice reconciliation and mismatch identifier. |
| 06 | **MCA Audit Trail** | [`06_MCA_Compliant_Audit_Trail.png`](./17_Other_Features/06_MCA_Compliant_Audit_Trail.png) | Ministry of Corporate Affairs compliant immutable audit trail tracking all record modifications. |
| 07 | **Tally Migration Tool** | [`07_Tally_XML_Excel_Migration_Tool.png`](./17_Other_Features/07_Tally_XML_Excel_Migration_Tool.png) | One-click migration bridge importing Tally ERP 9 / Tally Prime XML backups. |
| 08 | **Bulk CSV Importer** | [`08_Bulk_CSV_Importer.png`](./17_Other_Features/08_Bulk_CSV_Importer.png) | High-speed bulk data import wizard for chart of accounts and opening balances. |
| 09 | **Command Palette** | [`09_Command_Palette_Navigation.png`](./17_Other_Features/09_Command_Palette_Navigation.png) | Universal `Ctrl + K` quick-action palette for instant keyboard-first navigation. |
| 10 | **Shortcuts Cheat Sheet** | [`10_Keyboard_Shortcuts_CheatSheet.png`](./17_Other_Features/10_Keyboard_Shortcuts_CheatSheet.png) | Comprehensive keyboard shortcut overlay mapping familiar Tally keystrokes. |
| 11 | **Admin Email Logs** | [`11_Admin_Email_Audit_Logs.png`](./17_Other_Features/11_Admin_Email_Audit_Logs.png) | Platform administrative audit log for transactional OTP and notification emails. |

---

*Generated for Finvora ERP Product Presentation and Buyer Walkthrough.*
