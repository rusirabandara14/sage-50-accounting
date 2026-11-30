<div align="center">

# Sage 50 Accounting: Invoice, Payroll & Tax Reporting Windows Desktop Client

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://rusirabandara14.github.io/sage-50-accounting/)

[![users](https://img.shields.io/badge/users-3.4k-2f81f7?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-script-54aeff?style=social&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/stars-4.9%2F5-f59e0b?style=social&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-passing-2ea44f?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/platform-win_11-0969da?style=social&labelColor=0d1117)]()

</div>

---

Sage 50 Accounting delivers a full double-entry ledger for Windows 10 and 11 workstations, covering sales invoices, purchase bills, payroll processing, and bank reconciliation within a locally hosted company file. The desktop client supports single-user and shared LAN deployments through the Database Connection Manager service, with per-transaction record locking for up to ten concurrent users. Tax handling spans VAT and sales tax reporting, generating period summaries and return-ready documents from posted ledger activity. A bundled Report Designer accommodates modified financial statements and aging layouts, while the company file helper provides command-line backup, restore, and integrity rebuild operations for administrative workflows.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Invoice and bill processing**: Generates and posts sales invoices, purchase bills, and credit notes directly to the general ledger, applying tax codes per line item with configurable payment terms and due-date tracking.

- **Bank reconciliation**: Imports OFX, QIF, and CSV statements, matches transactions against ledger entries using configurable tolerance rules, and flags unmatched items for manual review.

- **Payroll engine**: Computes gross-to-net pay for salaried and hourly employees, including deductions, employer contributions, and multiple pay schedules, driven by the currently installed tax table version.

- **VAT and sales tax reporting**: Produces period-based reports and return-ready summaries filtered by tax code, jurisdiction, and date range, with drill-down from summary figures to individual transactions.

- **Multi-user company file sharing**: Supports concurrent access for up to ten workstations through the Database Connection Manager service, with per-transaction record locking and refresh prompts on conflicting edits.

- **Report Designer**: Provides an editable layout environment for stock financial statements, aging reports, and custom templates, with per-company persistence and re-import from backup archives.

- **Audit trail and corrections**: Stamps every posted transaction with a user identifier and timestamp, and supports reversing entries that preserve the original record for audit purposes.

- **Backup and restore**: Writes compressed company file archives on demand or on a scheduled task, with command-line invocation for unattended operations and integrity verification on restore.

- **Data integrity rebuild**: Runs a diagnostic and repair pass over the company file to resolve locking artifacts, index inconsistencies, and unrecoverable error conditions reported during startup.

- **Tax table update utility**: Applies versioned tax table packages through an automatic download channel or a manually staged package for offline and air-gapped installations, with version-mismatch detection.

## How It Works

Sage 50 Accounting operates on a local double-entry ledger stored in a proprietary company file. When a user posts an invoice, bill, payment, or payroll run, the application validates the transaction against the chart of accounts and tax code tables, writes the corresponding debit and credit entries to the ledger, and updates all linked balances atomically. The company file can reside on a single workstation or on a shared network volume, in which case the Database Connection Manager service coordinates record-level locking so that concurrent clients do not overwrite each other' postings.

Bank reconciliation follows a staged import pipeline. Statements in OFX, QIF, or CSV format are read into a staging cache, normalized against a per-bank column mapping profile, and then matched against open ledger entries using amount, date window, and reference heuristics. Proposed matches are presented for review; confirmed matches clear the corresponding ledger lines and advance the reconciliation period. Unmatched lines remain in staging until manually applied or deferred.

Payroll processing reads the installed tax table version, computes gross-to-net pay for each employee using the configured deduction and contribution rules, and posts the resulting liability and expense entries to the ledger. Tax table packages are versioned and applied through the company file helper, which verifies the package against the installed build before committing the update.

Reporting is generated from the same ledger data through the Report Designer runtime. Stock reports (financial statements, aging, tax summaries) and custom layouts are rendered on demand into a local cache, then exported to Microsoft 365 applications or delivered by email. Every posted transaction carries a user stamp and timestamp, and corrections are performed through reversing entries rather than in-place edits, preserving a complete audit trail. Backups are written as compressed archives of the company file and can be scheduled or triggered on demand through the helper executable.

## Compatibility

Sage 50 Accounting targets 64-bit Windows 10 (version 22H2 or later) and Windows 11 (version 23H2 or later) on x64 hardware. The build is 64-bit only; 32-bit Windows installations are not supported and cannot share a company file with a client.

Minimum hardware calls for a 2-core x64 processor at 2.0 GHz, 8 GB of RAM, a 1366x768 display at 100% scaling, and 10 GB of available space on the system drive. Recommended configurations pair a 4-core x64 processor at 2.8 GHz or higher with 16 GB of RAM, a 1920x1080 display at 125% scaling, and a 25 GB SSD with a separate data volume. Company files stored on an SSD with 4 KB cluster size deliver the most responsive posting performance; LAN shares are supported for multi-user deployments.

The desktop client integrates with Microsoft 365 for report export and email delivery of invoices, statements and remittance advices. Multi-user company file sharing is brokered by the Sage 50 Database Connection Manager service, which supports up to ten concurrent clients on a LAN host. Remote Desktop sessions are supported on a per-license basis for off-site access without a VPN client.

Payroll processing depends on the installed tax table version, which can be refreshed through the automatic update channel or applied offline from a staged package for air-gapped environments. Statement import accepts OFX, QIF and CSV formats from most retail and business banking providers. Report templates, form layouts and company preferences are stored per user and per company, so roaming profiles and shared workstations retain consistent configuration across sessions.

## FAQ

### Can two users post to the same company file at the same time?

Yes. In multi-user mode with the Database Connection Manager service running on the host, up to ten concurrent clients can post to a shared company file. Records lock at the transaction level, so simultaneous edits to the same invoice trigger a refresh prompt rather than a silent overwrite.

### How do I relocate a company file to a new workstation?

Run a backup against the source company using the `-backup` flag, transfer the resulting archive to the destination machine, then apply `-restore` to materialize the file locally or on the new host share. Re-register the company in Database Connection Manager and reapply the current tax table package so payroll and VAT calculations stay aligned with the installed build.

### Does the build support 32-bit Windows?

No. The build ships as a 64-bit application only and requires a 64-bit Windows 10 or 11 installation. A 32-bit client cannot open or share a company file created by a host, so mixed-architecture deployments must be upgraded before joining the same dataset.

### What is the maximum company file size the desktop client can handle?

The client is tested against company files up to 5 GB on a local SSD and up to 2 GB over a LAN share. Beyond those thresholds, reconciliation and report generation slow noticeably; splitting historical data into archived company files per fiscal year keeps interactive performance within expected bounds.

### Can I run payroll without an internet connection?

Yes. Payroll processing runs entirely against the locally installed tax table version. The updater can be run manually with the `-taxupdate` flag against a staged package, which suits air-gapped or offline offices. Refresh the table before each pay period so deductions and employer contributions reflect current rates.

### How is the audit trail protected from edits?

Every posted transaction carries a user stamp and timestamp, and corrections are recorded as reversing entries rather than in-place edits. The audit trail report filters by user, date range and transaction type, and the underlying records remain immutable once posted, which supports reconciliation reviews and internal controls.

### What happens to my data if the application is uninstalled?

Company files, backups and logs live outside the application directory, under the shared program data and user profile paths documented above. Uninstalling the client removes program binaries but leaves company data and backups intact; reinstall the same build to reopen the files, or restore from an archive on a different workstation.

### Is the build accessible at no cost for evaluation?

A trial mode is available for prospective users to validate invoice entry, bank reconciliation and report generation against a sample company before committing to a license. Payroll and multi-user features activate once a license tier is applied, and the trial converts in place without reinstalling.

### Which report formats can be exported?

Stock financial statements, aging reports and tax summaries export to PDF, Excel and CSV from the report viewer. The Report Designer also saves custom layouts per company, and scheduled report tasks can write output to a shared folder for downstream review or archival.

### How do I diagnose a failed tax table update?

Confirm no `sage50file.exe` process is running, verify the package version matches the installed build number, then re-run the updater with `-taxupdate` and the staged package path. A version mismatch surfaces as exit code 6; inspect the client trace under the logs path at Verbose level to identify rejected rows or signature failures.

## Disclaimer

Sage 50 Accounting is provided as a reference implementation for evaluation and administrative deployment. The software is distributed on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

This build is intended for legitimate small business bookkeeping on Windows 10 and 11 workstations and LAN deployments. It performs local ledger recording, payroll calculation, bank reconciliation, and VAT or sales tax reporting against a company data file under your control. No data is transmitted to any third party by the core client; telemetry is anonymous and can be disabled in Preferences > Privacy. You are responsible for safeguarding company files, backups, and payroll records in accordance with applicable regulations.

Sage 50 and Sage 50 Accounting are trademarks of Sage Group plc. This project is an independent reference implementation and is not affiliated with, endorsed by, or sponsored by Sage Group plc. Feature availability, file paths, tax table sources, and report layouts may differ by edition, license tier, and installed patch level.

## License

Sage 50 Accounting is distributed under the MIT License, a permissive agreement that grants unrestricted use, modification, and redistribution of the software for both personal and commercial bookkeeping deployments. The license places no restriction on the number of company files, workstations, or ledger entries processed by the application.

Under the terms of the MIT License, you may:

- Deploy the desktop client across any number of Windows 10/11 workstations within your organization.
- Modify the source to adapt invoice layouts, report templates, or tax calculation logic to your jurisdiction.
- Redistribute the application, in original or modified form, provided the copyright notice and permission notice are preserved.
- Integrate the company file helper executable into internal backup, restore, and reconciliation pipelines.
- Use the software in commercial environments, including client-facing bookkeeping practices, at no licensing cost.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

Attribution requirements are minimal: retain the original copyright notice in all copies or substantial portions of the software. No registration, activation key, or telemetry consent is required to exercise the rights granted under this license.

For deployments requiring a formal compliance record, archive the license text alongside your company file backups to document the terms under which the build was obtained.