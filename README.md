# 🛍 Old School POS - Retail & Clothes Boutique Cash Register

A fast, offline-first Point of Sale (POS) and Cash Register application for Android. Built for small businesses, retail stores, and clothes boutiques.

---

## ✨ Features

- **🏷 Product & Clothes Catalog Management**:
    - Supports product categories: *Clothes, Beverages, Snacks, Grocery, Bakery, and General*.
    - Stock level tracking with automated **⚠️ Low Stock** warning badges.

- **💵 Quick Cash & Change Calculator**:
    - Quick cash preset buttons (`Rs 100`, `Rs 500`, `Rs 1000`, `Rs 5000`, `Exact`).
    - Real-time calculation of **Change Due** or remaining bill balance.

- **🧾 Native Receipt Printing**:
    - Direct integration with Android's `PrintManager` for Bluetooth/wireless printing or saving receipts as PDF.

- **⚙ Custom Store Branding & Tax Settings**:
    - Customize Store Name, Subtitle, Address, Phone Number, Tax/VAT rate (%), Low Stock Threshold, and Receipt Footer message.

- **📊 Sales Analytics & CSV Export**:
    - Dynamic daily summary reports (Sales count, Revenue, Items sold, Low stock alerts).
    - Export full transaction history to `.csv` files for Excel/bookkeeping using Android's native file picker (`ACTION_CREATE_DOCUMENT`).

- **↩ Receipt Reprint & Void Sales**: Reprint any past receipt, or void a sale to return its items to stock (voided sales are excluded from reports).

- **💾 Data Backup & Restore**:
    - Complete JSON database backup and restore functionality.

---

## 🛠 Tech Stack & Architecture

- **Platform**: Android (Min SDK 24 / Target SDK 37)
- **Language**: Kotlin & JavaScript (ES6)
- **Architecture**: Hybrid Native Android WebView (`WebViewClient` + `WebChromeClient`)
- **Native Android APIs**:
    - `PrintManager` & `PrintDocumentAdapter`
    - `ActivityResultContracts.StartActivityForResult` (`ACTION_CREATE_DOCUMENT`, `ACTION_GET_CONTENT`)
    - `OnBackPressedDispatcher`
    - `ViewCompat` Window Insets (Edge-to-Edge display)

---

## 🚀 How to Build & Run

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/codeaiboy/Open-POS.git
   cd Open-POS
   ```

2. **Open in Android Studio**:
    - Open Android Studio ➔ **Open an Existing Project** ➔ Select the `Open-POS` folder.

3. **Build APK**:
    - Run Gradle task via terminal or Android Studio:
      ```bash
      ./gradlew assembleDebug
      ```
    - Generated APK location: `app/build/outputs/apk/debug/app-debug.apk`

---

## 📄 License
Licensed under the [MIT License](LICENSE).