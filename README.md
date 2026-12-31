# CreateBills — Official Releases

[![Official Website](https://img.shields.io/badge/Website-createbills.com-0071e3?style=flat-square)](https://createbills.com/)
[![Latest Release](https://img.shields.io/github/v/release/Rishabh-CodeLine/CreateBills_Releases?label=Latest%20Version&color=0071e3&style=flat-square)](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-1d1d1f?style=flat-square)](#download-latest-release)
[![Offline](https://img.shields.io/badge/Mode-100%25%20Offline%20SQLite-16a34a?style=flat-square)](#key-features)

**[CreateBills](https://createbills.com/)** is a 100% offline desktop **Indian GST Billing, POS 2.0, and Inventory Management** application built natively for **Windows & macOS**.

- **Official Website:** [https://createbills.com](https://createbills.com/)
- **Solutions:** [GST Billing for macOS](https://createbills.com/gst-billing-mac.html) · [Retail & Kirana POS 2.0](https://createbills.com/retail-pos-software.html) · [Wholesale & Dual UOM](https://createbills.com/wholesale-gst-billing.html) · [Docs & Shortcuts](https://createbills.com/docs.html)

> This repository hosts **official compiled installers and auto-update metadata** for CreateBills.

---

## Download Latest Release (`v3.0.7`)

All installers are hosted under [**GitHub Releases → Latest**](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest):

| Platform | Package | Download |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (Recommended) | [CreateBills-Setup-3.0.7.exe](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest/download/CreateBills-Setup-3.0.7.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (No Install / USB) | [CreateBills-3.0.7.exe](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest/download/CreateBills-3.0.7.exe) |
| **macOS (Apple Silicon M1–M4)** | Universal Disk Image | [CreateBills-3.0.7-arm64.dmg](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest/download/CreateBills-3.0.7-arm64.dmg) |
| **macOS (Intel x64)** | Disk Image | [CreateBills-3.0.7.dmg](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases/latest/download/CreateBills-3.0.7.dmg) |

---

## Editions (Offline Ed25519 Activation)

| Edition | Included |
| :--- | :--- |
| **Free** | 1 Company, up to 50 Sales Invoices/month, Quotations, Contacts, Items/Services, Payments, Expenses, Standard A4 PDF Template, AES-256 Local Backups. |
| **Pro** | Unlimited Companies & Invoices, Quick POS 2.0, Recurring Invoices, Purchases/Orders/Returns, Custom Invoice Designer & Thermal Templates, Barcode Labels, Multi-Warehouse, Wi-Fi LAN Sync, GSTR-1/3B JSON, E-Way/E-Invoice JSON & Tally Prime XML. |
| **Enterprise** | Everything in Pro + Multi-User Staff Accounts (RBAC), Full Immutable Audit Log, and Multi-PC Organization Licensing. |

---

## Key Features

- **GST Billing & Document Lifecycle** — Tax Invoices, Quotations, Proforma, Sales/Purchase Orders, Delivery Challans, Credit/Debit Notes, Partial Document Conversion, Custom Invoice Fields, and Original/Duplicate/Triplicate print copies.
- **Quick POS 2.0** — Barcode scanning (`5*CODE` multiplier), live dynamic UPI QR, Udhaar/Credit billing, held carts, Cashier Shift & Z-Report, 1-click counter returns, and **POS Customer-Facing Second Display**.
- **Inventory & Dual UOM** — Box ↔ Piece conversions (35 GST UQC units), Multi-Warehouse stock transfers, Batch/Expiry tracking, Serial/IMEI tracking, and configurable Negative-Stock Guard.
- **GST & CA Compliance** — GSTR-1, GSTR-2B, GSTR-3B summaries, HSN/Tax-Rate summary table on printed PDFs, E-Way / E-Invoice JSON export, Tally Prime XML export, and CA Monthly Pack.
- **B2B & Export Ready** — Party-Specific Contract Price Lists, Lump-Sum FIFO Party Settlement, Multi-Currency & Export/SEZ invoices (`INR`, `USD`, `EUR`, `GBP`, `AED` with LUT/Bond & Shipping Bill fields).
- **Printing & Sharing** — Thermal receipts (58mm, 76mm, 80mm, 112mm) + A4, A5, and Letter PDFs, WhatsApp reminders, and built-in Direct SMTP Email with auto-attached invoice PDFs.
- **Flexible & Private** — 4 Business Mode Presets (*Simple Billing*, *POS & Inventory*, *Billing + Inventory*, *Full Suite*), English & Hindi UI, AES-256 encrypted backups, LAN Companion, and **Offline License Activation**.

---

## System Requirements

| Requirement | Minimum |
| :--- | :--- |
| **Operating System** | Windows 10 / 11 (64-bit) or macOS 12+ |
| **RAM** | 4 GB (8 GB recommended) |
| **Disk Space** | 300 MB free space |
| **Printers** | Any A4 / A5 / Letter printer or 58–112mm Thermal printer |
| **Internet** | Optional — works 100% offline (only used for update checks & SMTP email) |

### First-Launch Note
- **Windows:** If Windows SmartScreen displays a prompt on first launch, click **More info → Run anyway**.
- **macOS:** Drag **CreateBills** into **Applications**, then right-click → **Open** on first launch.

---

## Release History

| Version | Highlights |
| :--- | :--- |
| **`v3.0.7`** | Hardened Offline Ed25519 Licensing Security: mandatory timing-safe `licenseBindSeal`, dual SQLite + disk anti-clock-rollback seals, future-`iat` rejection, tamper-proof monotonic 50-invoice/month Free quota (cannot be reset by deleting invoices), IPC print/thermal template enforcement, production DevTools lockout, and automated CI security test suite. |
| **`v3.0.6`** | Enforced **Free, Pro & Enterprise** editions with backend-verified offline Ed25519 licensing (Free: 1 company, 50 invoices/month, Sales/Quotations, standard A4 PDF; Pro: unlimited companies & invoices, POS 2.0, Recurring, Purchases/Orders/Returns, Custom Templates, Barcodes, Multi-Warehouse, LAN Sync, GST/Tally exports; Enterprise: Multi-User RBAC, Audit Log, Multi-PC keys), live sidebar quota pill, and 1-click Machine ID copy. |
| **`v3.0.5`** | Windows Native ListView Selection (`Click`, `Ctrl+Click`, `Shift+Click`, `Ctrl+A`, double-click stays selected), Gmail-style zero-shift header selection bar, Contacts multi-select & bulk delete, Right-Click Row Context Menus, Sticky Table Headers, Comfortable/Compact Row Density Toggle, Smart Search Empty States, Centered Circular Table Loading Spinner, Native Desktop `Ctrl+A` guard, Layered `Escape` handling, and Circular Back Button with preserved page/filter/selection state. |
| **`v3.0.4`** | Exact Tax-Inclusive & LUT Zero-Rated Export GST parity with automated CI math test suite, Global 6-Theme Floating Tooltips, Natural Hindi (`हिन्दी`) overhaul, Compact KPI summary strips, Dedicated POS Catalog Scrolling & Aligned Category Bar, 1-Click Record Payment / Adjust Stock / Repeat Last Invoice shortcuts, and always-available Items & Services in Simple Billing. |
| **`v3.0.3`** | 6 Professional Themes (*Fluent Dark*, *Fluent Light*, *Liquid Glass*, *Executive Slate*, *Corporate Ivory*, *Emerald Fintech*), Multi-Page Table Selection with Bulk Mark Paid / Bulk Delete / Bulk Print, Popup-Aware Global Progress Bar & Anti-Double-Click Loaders, Touch-Friendly POS with Resizable Cart Panel & On-Screen Keypad, Keyboard-Navigable Search & Dropdowns (`↑`/`↓`/`Enter`/`Tab`), Persistent Window State, and Windows 11 Barcode Label Printing fix. |
| **`v3.0.0`** | Visual Barcode & MRP Sticker Designer (6 presets + field toggles), Multi-Company Consolidated Overview, and NIC E-Invoice / E-Way Pre-Upload Validator. |
| **`v2.9.0`** | System Tray quick launcher, Proactive Update Banner, Slide-Over Quick-View Drawer, 4 Printable Invoice Layouts, and 1-Click Clear Demo Data & Start Fresh. |
| **`v2.8.0 – v2.8.2`** | 1-Click Background Auto-Updater (`electron-updater`), Balanced Trial Balance Report, TDS & TCS Summary, Multi-Bank/Cash/UPI Accounts, and Enforced Role-Based Staff Permissions (including POS Cashier). |
| **`v2.7.1`** | Hardened Ed25519 Offline Licensing (OS MachineGuid, anti-clock-rollback, bind seal) & official Light/Dark brand wordmarks. |
| **`v2.7.0`** | Offline Ed25519 License Activation, Multi-Currency & Export/SEZ Invoices, Party-Specific Contract Price List, Partial Document Conversion, POS Customer-Facing Second Display, Public Auto-Update & CI/CD. |
| **`v2.6.0`** | Native Fluent Confirm Dialogs & Global Toasts, GST HSN/Tax-Rate Summary Table on PDFs, Configurable Negative-Stock Guard, Overdue Follow-Up Tracker, Direct SMTP PDF Email. |
| **`v2.5.0`** | Actionable Command Center Dashboard, Remember Me login, Tax-Inclusive GST toggle, Portaled Searchable Comboboxes, Custom Invoice Fields, Print Copy Watermarks, `F1` Keyboard Shortcuts. |
| **`v2.4.0`** | POS 2.0: Cashier Shift & Z-Report, Live On-Screen Dynamic UPI QR, Udhaar/Credit mode, Barcode `5*CODE` multiplier, Fullscreen Focus Mode, 1-Click Counter Return. |
| **`v2.3.0`** | Workspace Business Mode Presets & 11 Modular Feature Toggles, Freight/Packing with GST, LR/GR Dispatch fields, Lump-Sum FIFO Party Settlement, Tally Prime XML export. |
| **`v2.2.0`** | Inline Quick-Create Party/Item, Last-Sold Rate Memory, Draft Auto-Save, Live GSTIN Checksum Verify, CA Monthly Pack, Party Statement PDF, Wi-Fi LAN Companion, Auto-Backup. |
| **`v2.0 – v2.1`** | Dual UOM (Box ↔ Piece), Print Studio, Multi-Warehouse, GSTR-1/2B/3B, E-Way/E-Invoice JSON, AES-256 Backups, English & Hindi UI. |

---

## Auto-Updates

CreateBills checks this repository's [Releases](https://github.com/Rishabh-CodeLine/CreateBills_Releases/releases) from **Settings → About & Updates** so you can always see when a new version is available.
