# XPense v1.2.3

**Android Update Release · 2026**

- Fixed date-label alignment in the Monthly Cash Flow chart.
- Improved alignment between the chart's date labels, vertical grid lines and plotted data.
- Preserved the existing dashboard layout and chart functionality.

---

# XPense v1.2.2

**Android Update Release · 2026**

- Replaced the persistent dashboard update card with a compact white-and-purple update popup over the Home content.
- Added a bell-and-alert icon, concise version message, and Install Update button.
- The update prompt is remembered per available version and shown at most once every seven days if ignored.
- After installing the offered version, version comparison automatically stops showing that update prompt.
- Retained the adaptive Android launcher icon and expense distribution chart fix from version 1.2.1.

---

# XPense v1.0.0

**Official First Release**

| Release Information | Details |
|:--|:--|
| Developer | Vertex Integrated Developments Co. (VID) |
| Release | 1.0.0 |
| Platforms | Android and Windows |
| Framework | .NET 10 MAUI |
| Database | SQLite |
| Release Year | 2026 |

## 1. Introduction

XPense makes its official debut as a personal finance recording and planning application.

Version 1.0.0 introduces the core tools for managing personal financial records, monitoring available balances, tracking savings goals and maintaining financial plans.

The application is designed around local data storage, providing access to its core functionality without requiring an online account.

## 2. Features

### 2.1 Overview

The Overview screen provides a summary of personal financial activity, including:

- Available balance.
- Current-month income and expenses.
- Recent financial transactions.
- Active savings goals.

### 2.2 Activity Management

Record and manage personal income and expenses.

Available operations include:

- Creating transactions.
- Editing existing transactions.
- Deleting transactions.
- Searching by category, description or amount.
- Filtering by transaction type and date period.

### 2.3 Savings Management

Create and manage personal savings goals.

Users can:

- Create, edit and delete savings goals.
- Record contributions and withdrawals.
- Monitor savings progress.
- View individual savings goal histories.

### 2.4 Financial Plans

Create, edit and manage personal financial planning notes.

This feature provides a dedicated space for recording financial intentions and plans.

### 2.5 Settings

Configure basic application preferences, including:

- Preferred display currency.
- Optional starting balance.

UGX is the default display currency.

## 3. Technical Overview

XPense v1.0.0 is built using:

- C# and .NET MAUI.
- SQLite for local database storage.
- Decimal-based financial calculations.
- Native application interfaces for supported platforms.

Core financial records are persisted locally on the device.

## 4. Privacy and Data Storage

XPense does not require mandatory registration or sign-in.

Financial records are stored in a local SQLite database within the application's data directory. The included functionality does not depend on a hosted backend or cloud account.

## 5. Known Limitations

The following capabilities are not included in version 1.0.0:

- Cloud synchronisation.
- In-app backup and restore.
- Customisable transaction categories.
- Multiple transaction currencies within one ledger.
- Automatic exchange-rate conversion.
- Custom date-range reporting.
- Editing or deleting individual savings contribution and withdrawal entries through the interface.

These limitations define the current scope of the first release.

## 6. Release Summary

XPense v1.0.0 establishes the application's core personal finance management functionality across Android and Windows.

Future releases may introduce additional capabilities and improvements.

---

**XPense — Track · Manage · Grow**

*Developed by Vertex Integrated Developments Co. (VID).*

© 2026 Vertex Integrated Developments Co. All rights reserved.