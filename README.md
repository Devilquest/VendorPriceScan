<div align="center">

# Vendor Price Scan

**Scans and saves item vendor sell prices for World of Warcraft Vanilla 1.12.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![WoW Version](https://img.shields.io/badge/WoW-1.12.x-orange.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#usage)
- [Integration with AHPriceChecker](#integration-with-ahpricechecker)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

Vendor Price Scan is a standalone World of Warcraft Vanilla (1.12.x) addon that scans bag items whenever a merchant window opens and saves their vendor sell prices in an account-wide database. Saved prices can be displayed in item tooltips, viewed in a searchable database window, and shared with [AHPriceChecker](https://github.com/Devilquest/AHPriceChecker).

---

## Key Features
- **Merchant Bag Scanning**: Scans all sellable items in bags and saves their vendor sell prices when visiting a merchant.
- **Tooltip Integration**: Displays stored vendor sell prices in item tooltips (configurable).
- **Searchable Database**: Views all scanned prices in a searchable window with rarity filtering and sorting.
- **Account-Wide Storage**: Saves scanned prices across all characters on the account while keeping tooltip preferences per character.
- **AHPriceChecker Compatibility**: Shares scanned data with [AHPriceChecker](https://github.com/Devilquest/AHPriceChecker) to identify profitable Auction House listings.

---

## Installation

### Method 1: Direct Download (Recommended)
1. Click the **`<> Code`** button at the top of the repository page.
2. Select **Download ZIP**.
3. Extract the ZIP file.
4. Rename the folder from `VendorPriceScan-main` to `VendorPriceScan` (remove `-main`).
5. Move the `VendorPriceScan` folder to `World of Warcraft/Interface/AddOns/`.
6. Restart WoW or type `/reload` in-game.

### Method 2: Git Clone
Navigate to the WoW installation folder's `Interface/AddOns/` directory and run:
```bash
git clone https://github.com/Devilquest/VendorPriceScan.git
```

### Verification
After installation, the folder structure should match:
```text
World of Warcraft/
└── Interface/
    └── AddOns/
        └── VendorPriceScan/
            ├── VendorPriceScan.toc
            ├── VendorPriceScan_Constants.lua
            ├── VendorPriceScan_UI.lua
            └── VendorPriceScan.lua
```

**Common Issues:**
- **Incorrect (too nested)**: `AddOns/VendorPriceScan-main/VendorPriceScan/`
- **Correct**: `AddOns/VendorPriceScan/`

---

## Requirements
- **Game Version**: World of Warcraft 1.12.x (Vanilla).
- **Dependencies**: None (standalone addon).

---

## Usage

### Basic Usage
The addon runs in the background during normal gameplay:
1. **Visit Vendors**: Opening a merchant window scans all items currently in bags and saves their vendor prices.
   - *Note: Items that cannot be sold (e.g., Hearthstone) are ignored.*
2. **Check Tooltips**: Hover over items in bags or the Auction House to view their vendor sell price.

### Slash Commands
- `/vps` or `/vendorpricescan`: Display addon status and saved item count.
- `/vps show`: Open the database window to search, filter, sort, and view all saved prices.

### Configuration
Tooltip behavior is configured inside the database window (`/vps show`):
- **Show prices in tooltips**: Toggle vendor price display in tooltips.
- **Show 'Vendor Price:' label**: Toggle the `Vendor Price:` text label in tooltips.

---

## Integration with AHPriceChecker

Vendor Price Scan pairs with [AHPriceChecker](https://github.com/Devilquest/AHPriceChecker) for Auction House price comparisons:

- **VendorPriceScan** builds an account-wide price database by scanning items in bags at merchants.
- **AHPriceChecker** reads this data to scan the Auction House and highlight items selling for less than their vendor price.

**Setup Workflow:**
1. Install and enable both addons.
2. Visit vendors to scan items in bags.
3. Open the Auction House; AHPriceChecker reads the scanned prices.
4. **Important**: After scanning new items, run `/reload` or log out so AHPriceChecker sees the updated data.

---

## Technical Details

### Saving Data
Data is saved to `SavedVariables/VendorPriceScan.lua` (account-wide in `VendorPriceScan_Data`, with per-character tooltip preferences in `VendorPriceScan_CharData`). A clean logout or `/reload` is required to write data to disk.

### File Structure
```text
VendorPriceScan/
├── VendorPriceScan.toc            Addon manifest and SavedVariables declaration
├── VendorPriceScan_Constants.lua  Colors, UI strings, rarity definitions, and sort modes
├── VendorPriceScan_UI.lua         Database browser window and settings controls
└── VendorPriceScan.lua            Core merchant scanner, tooltip hooks, and slash commands
```

---

## Troubleshooting
- **Prices not showing in tooltips**: Verify **Show prices in tooltips** is checked in `/vps show` and confirm the item has been scanned at a merchant.
- **Database window is empty**: Visit a merchant to scan items. Only items present in inventory are scanned.
- **New scans do not show in other addons**: Run `/reload` or log out to update shared data.
- **Data lost after crash**: WoW only saves `SavedVariables` on clean logout or `/reload`. Run `/reload` after large scanning sessions.
- **Items show `(not in cache)`**: Normal for items not yet loaded into the local cache. Hover over them to update the cache.

---

## Known Limitations
- **Reload Required**: Other addons (such as [AHPriceChecker](https://github.com/Devilquest/AHPriceChecker)) cannot see newly scanned prices until `/reload`.
- **Bag Scanning Only**: Scans only items present in bags when visiting a vendor.
- **Sellable Items Only**: Items that cannot be sold to vendors are ignored.
- **WoW Version**: Compatible only with World of Warcraft 1.12.x (Vanilla).

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[AHPriceChecker](https://github.com/Devilquest/AHPriceChecker)**: WoW 1.12 addon that highlights Auction House buyouts below vendor sell price.
- **[AHPriceMemory](https://github.com/Devilquest/AHPriceMemory)**: WoW 1.12 addon that remembers and auto-fills Auction House prices per item and stack size.
- **[MageUtility](https://github.com/Devilquest/MageUtility)**: WoW 1.12 interface for Mage teleports, portals, and mana gems.
- **[RaidConsumableChecker](https://github.com/Devilquest/RaidConsumableChecker)**: WoW 1.12 raid consumable tracker with inventory counts and buff timers.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Merchant bag scanning**: Automatic scanning and storage of vendor sell prices at merchants.
  - **Tooltip integration**: Configurable vendor sell price display and label toggle in item tooltips.
  - **Searchable database window**: In-game browser with search, rarity filtering, and sorting.
  - **AHPriceChecker integration**: Shared `VendorPriceScan_Data` storage for Auction House profit checks.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
