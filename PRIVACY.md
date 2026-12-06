# Privacy Policy — Barcode Label Maker

**Last Updated:** December 2026  
**Extension Name:** Barcode Label Maker  
**Developer:** WebUtilityStudio

---

## 1. Zero Data Collection & 100% Local Processing

**Barcode Label Maker** runs entirely offline inside your Google Chrome browser. All barcode generation, check-digit calculation, SVG/PNG rendering, ZIP archive creation, and print-sheet formatting are performed locally on your device.

- **No Personal Data Collected:** We do not collect, store, sell, rent, or transmit your name, email address, IP address, browsing history, SKUs, product titles, or generated barcode values.
- **No Remote Servers or Analytics:** The extension never sends HTTP requests, telemetry, tracking pixels, cookies, or third-party analytics from the extension UI (`sidepanel.html`, `welcome.html`, or `print.html`).
- **No External Scripts or CDNs:** Every JavaScript library and stylesheet (`jsbarcode`, `fflate`, Tailwind styles) is bundled 100% locally inside the extension package.

---

## 2. Browser Permissions Explained

Barcode Label Maker requests only the minimum Chrome Manifest V3 permissions required to function:

- **`sidePanel`:** Displays the extension inside Chrome's native persistent Side Panel alongside any browser tab so you can copy product SKUs and barcodes without the window closing.
- **`storage` (`chrome.storage.local`):** Saves your local preferences on your own device only — including light/dark theme choice, recent barcode history (up to 10 items), last selected format, export counter for optional feedback prompts, print border mode, and the temporary print-sheet job shared locally between the Side Panel and Print Preview tab.

Barcode Label Maker requests **no host permissions** (`host_permissions` is empty/unused) and never reads or modifies the content of websites you visit.

---

## 3. Data Retention & Deletion

Because all preferences and recent barcode entries exist solely in `chrome.storage.local` on your device:

- You can clear your recent barcode list at any time using the **Clear** button inside the extension.
- Removing or uninstalling Barcode Label Maker from Chrome permanently deletes all locally stored extension data.

---

## 4. Chrome Web Store User Data Policy Compliance

Barcode Label Maker complies strictly with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the Limited Use requirements. Because no user data leaves your browser, no data is ever shared with third parties or used for advertising, profiling, or creditworthiness evaluation.

---

## 5. Contact

If you have questions about this Privacy Policy, you can contact **WebUtilityStudio** via our [Feedback & Support form](https://webutilitystudio.github.io/barcode-label-maker-privacy/uninstall.html) or via the support link listed on the Chrome Web Store listing page for **Barcode Label Maker**.
