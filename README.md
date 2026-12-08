# Warehouse_Master

**Own your warehouse data. Zero monthly ERP subscriptions.**

Free, private, self-contained **Windows 10 / 11 (x64)** wholesale, importing, and warehouse ERP built on Windows' native **SQLite** engine — with **UPC & 2D QR code scanning**, **tiered invoicing**, **landed COGS shipment tracking**, **multi-item warehouse transfers**, **physical count sheets**, and **Intuit QuickBooks / US Federal Tax (IRS Form 1125-A)** exports.

- **Website:** https://noanchors.org/warehouse-master.html
- **Latest Downloads:** [GitHub Releases](https://github.com/alliancewinescorp-png/warehouse-master/releases/latest)
- **Direct Cloudflare R2 Mirrors:**
  - Installer: `https://pub-24c46d6c9db448eeb06ad797ed36818e.r2.dev/Warehouse-Master-Setup-1.0.0.exe`
  - Portable ZIP: `https://pub-24c46d6c9db448eeb06ad797ed36818e.r2.dev/Warehouse-Master-1.0.0-win-x64-portable.zip`
- **Cost:** `$0` forever — no subscriptions, no accounts, no ads, no cookies, no telemetry, zero cloud lock-in.

---

## Key Features

- **Smart Invoicing & Tiered Pricing:** Live **Price 1 / Price 2 / Price 3** pricing, automatic **Last Price Paid** reorder highlighting, flexible `%` or `$` item and invoice discounts, Delivery / Fuel Surcharge, atomic **Edit / Void** stock reconciliation, Windows multi-page printing, and standalone HTML/PDF export.
- **UPC & 2D QR Scanner Ready:** Plug-and-play USB/Bluetooth keyboard-wedge scanning, Win32 Serial COM scanner support, and a local TCP companion bridge (`127.0.0.1:18765`) parsing plain, Key=Value, pipe-delimited, and JSON QR codes.
- **Individualized Warehouse Operations:**
  - **Shipment Arrivals (Receiving):** Recall existing SKUs or add new ones on arrival; track BOL #, Supplier Invoice/Date/Terms, variable logistics COGS, and automatic prior-cost increase alerts.
  - **Customer Returns:** Restock or write-off damaged stock with credit tracking.
  - **Multi-Item Warehouse Transfers:** Transfer multiple products in one atomic manifest with required **Authorized By** sign-off.
  - **Samples, Spoilage & Adjustments:** Log samples by **Sales Associate** or **Customer**, plus landscape **Physical Inventory Count Sheets**.
- **QuickBooks & US Federal Tax Exports:** Export **Intuit QuickBooks Desktop (`.iif`)**, **QuickBooks Online (`.csv`)**, and **IRS Schedule C / Form 1120 / Form 1125-A (COGS)** tax summaries (CSV + printable HTML/PDF packet).
- **One-Time Business Setup & Theme Customization:** First-run installation wizard for Business Name, Address (State/Province & Country), Phone, Email, and Permit(s) #, plus a customizable flat dark SERA-inspired UI.

---

## Downloads (Windows 10 / 11 x64)

| File | SHA-256 |
|---|---|
| `Warehouse-Master-Setup-1.0.0.exe` (35.94 MB) | `FD483288A34BC029FC9EB19385A812AA54A2233B54CC1B38BFB856DA64742F23` |
| `Warehouse-Master-1.0.0-win-x64-portable.zip` | `EFB96DB5ED8D366225C95964E9FB28940A06D0F2E568C674DE805F218DE4DE12` |

Verify installer integrity in Windows PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Warehouse-Master-Setup-1.0.0.exe" -Algorithm SHA256
```

*(Note: Windows SmartScreen may show a first-run prompt on newly released independent software — click **More info → Run anyway**.)*

---

## Package Managers

- **winget (once merged):** `winget install NoAnchors.WarehouseMaster`
- **Scoop (via No Anchors bucket):** `scoop bucket add noanchors https://github.com/alliancewinescorp-png/scoop-noanchors && scoop install warehouse-master`
