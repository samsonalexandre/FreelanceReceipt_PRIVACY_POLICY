# Privacy Policy — FreelanceReceipt

**Last updated: 2026-07-10**
**Developer: Alexandre Samson · adp.samson@gmail.com**

---

## 1. Overview

FreelanceReceipt ("the App") is an Android application that helps freelancers scan, categorise, and export expense receipts. This Privacy Policy explains what data the App collects, how it is used, and your rights as a user.

By using FreelanceReceipt you agree to the practices described in this policy.

---

## 2. Data We Collect

### 2.1 Account Data (Firebase Authentication)
When you register or sign in, we collect:
- **Email address** — used to identify your account.
- **Google account name and profile picture** — if you choose "Sign in with Google".

This data is processed by **Google Firebase Authentication**. We do not store your password; Firebase handles credential management securely.

### 2.2 Receipt Data (stored locally on your device)
All receipt records you create are stored **only on your device** in a local database (SQLite via Room). This includes:
- Merchant name
- Amount and VAT rate
- Category
- Date and time of the receipt

This data is **never transmitted to our servers**. It is not shared with third parties.

### 2.3 Camera
The App requests camera permission to photograph receipts for scanning. Photos are processed on-device to extract text (OCR) and are **not uploaded or stored** as image files — only the extracted data fields listed above are saved.

### 2.4 Biometric Data
If you enable the biometric lock, the App uses Android's BiometricPrompt API. Your fingerprint or face data **never leaves your device** and is never accessible to us.

### 2.5 Purchase Data (Google Play Billing)
When you purchase the Premium upgrade, the transaction is processed by **Google Play**. We receive only a purchase token to confirm and acknowledge the purchase. No payment card details are ever shared with us.

### 2.6 Gift Codes
If you activate a gift code, the code is validated locally. No personally identifiable information is transmitted.

---

## 3. How We Use Your Data

| Data | Purpose |
|---|---|
| Email address | Account authentication, password reset |
| Google profile | Google Sign-In only |
| Receipt records | App functionality — displayed, exported, deleted by you |
| Purchase token | Confirming and restoring your Premium status |

We do **not** use your data for advertising, analytics profiling, or any purpose beyond providing core app functionality.

---

## 4. Third-Party Services

The App integrates the following third-party services, each governed by their own privacy policies:

| Service | Purpose | Privacy Policy |
|---|---|---|
| Google Firebase Authentication | User login | https://firebase.google.com/support/privacy |
| Google Play Billing | In-app purchase | https://policies.google.com/privacy |

No analytics SDK (e.g. Firebase Analytics, Crashlytics, Amplitude) is included in the App.

---

## 5. Data Storage and Security

- Receipt data is stored **locally** on your device. Uninstalling the App will delete all local data.
- Firebase Authentication data is stored on Google's servers in accordance with Google's security standards.
- We apply reasonable technical measures to protect account data but cannot guarantee absolute security over internet transmission.

---

## 6. Data Retention

- **Account data**: retained as long as your account exists. You may delete your account by contacting us (see Section 9).
- **Local receipt data**: retained until you delete individual records or uninstall the App.

---

## 7. Your Rights

Depending on your jurisdiction, you may have the right to:
- **Access** the personal data we hold about you.
- **Correct** inaccurate data.
- **Delete** your account and associated data.
- **Object** to or **restrict** processing.
- **Data portability** — the App's built-in CSV/PDF export gives you your receipt data in a portable format at any time.

To exercise these rights, contact us at **adp.samson@gmail.com**.

---

## 8. Children's Privacy

FreelanceReceipt is intended for users aged **16 and older** (or the applicable minimum age in your country). We do not knowingly collect data from children. If you believe a child has provided us with personal data, please contact us so we can delete it.

---

## 9. Account Deletion

You can request deletion of your account and all associated data at any time.

**How to request deletion:**
Send an email to **adp.samson@gmail.com** with the subject line **"Delete My Account"** from the email address associated with your FreelanceReceipt account.

**What gets deleted:**
- Your Firebase Authentication account (email address, login credentials) is permanently deleted.
- Your Google Play purchase token association is removed from our records.
- We will confirm deletion by email within **14 days**.

**What is not affected by this request:**
- Receipt data stored locally on your device is never transmitted to us and is not covered by this process — you can delete it at any time within the App, or automatically by uninstalling the App.
- Purchase records may be retained by Google Play for accounting and legal purposes independent of your FreelanceReceipt account; see Google Play's own policies for details.

---

## 10. Contact

Alexandre Samson
**Email:** adp.samson@gmail.com

---

## 11. Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted in the App's settings screen and/or in the Play Store listing. The "Last updated" date at the top reflects the most recent revision. Continued use of the App after changes constitutes acceptance of the updated policy.
