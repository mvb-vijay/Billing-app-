LUCID LAB BILLING - ANDROID INSTALLATION

This is an installable offline-first web app (PWA). It is not a native APK.
It is designed to be installed on Android using Chrome's Add to Home screen / Install app option.

IMPORTANT FIRST-TIME SETUP
1. Host this folder on an HTTPS static host (for example, your own web hosting or a private HTTPS static site).
2. Open the hosted index.html URL in Chrome on the Android phone.
3. Create your 4-digit administrator PIN.
4. Use the app. After the first load, the service worker caches the app files for offline use.
5. In Chrome menu, choose Install app or Add to Home screen.

OFFLINE LIMITATION
Service workers require HTTPS (or localhost). Opening index.html directly as a file does not enable reliable offline installation. Once installed and cached, billing and local data work offline.

DATA AND BACKUP
- Patient and bill data are stored in browser localStorage on this device.
- Use Backup & Settings > Download backup regularly.
- Keep exported JSON backups in a secure location. They contain patient information.
- Clearing Chrome site data may erase local records.

BILLING FEATURES
- 385 investigations imported from All In One Prices.pdf.
- Normal MRP selected by default; special price selectable per test.
- Custom price override per bill.
- Per-test percentage/fixed discount and additional bill-level percentage/fixed discount.
- Cash, UPI and Card; paid/partial/unpaid status.
- Invoice history, print/save as PDF, WhatsApp text sharing.
- Editable test master and lab details.

SOURCE TARIFF NOTES
All 385 serial numbers were imported from the supplied PDF. Two rows have special price above MRP in the source: Cryptosporidium (MRP 360, special 600) and Reducing Substances, Stool (MRP 100, special 130). They were preserved as printed and should be verified by the administrator.

This is a first version. Before real clinical/business deployment, test on the target phone, verify all prices against the original tariff, and establish secure backup handling. The invoice is a basic cash receipt template and does not automatically calculate GST.
