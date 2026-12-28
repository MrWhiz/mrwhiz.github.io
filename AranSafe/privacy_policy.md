# Privacy Policy for AranSafe

**Effective Date:** December 28, 2026  
**Last Updated:** December 28, 2026  
**App Name:** AranSafe  
**Package Name:** `com.mrwhiz.aransafe`  
**Developer:** MrWhiz (`mr.whiz1986@gmail.com`)

---

## 1. Overview

**AranSafe** is an offline-first encrypted personal document vault for Android. Your privacy is the core principle of this app: your documents, identity records, bank & card details, certificates, insurance policies, property records, investments, secure notes, family member labels, and attachments are **encrypted and stored locally on your device**.

We do not operate servers that store your vault contents, we do not run advertisements, and we do not sell or rent your personal data.

---

## 2. Information We Collect & How It Is Used

### A. Vault Data (Stored Locally Only)
Everything you add inside AranSafe is stored strictly on your device using Android Keystore **AES-256-GCM** encryption:
- Identity documents (Passport, Aadhaar, PAN, Driving Licence, Voter ID, etc.)
- Bank account details, masked card last-four digits, deposits, loans, and IFSC/branch metadata
- Certificates, insurance policies, warranties, property documents (with folders), gold & silver records, bonds & savings, mutual funds & shares, and secure notes
- Family member labels (e.g., Self, Spouse, Child 1) used to organize your records
- Reminder schedules and expiry/premium due dates
- Uploaded files and scanned PDF attachments (stored inside app-private encrypted storage)

**AranSafe never transmits your vault records, document numbers, or attachments to any developer-owned server.**

### B. Security & Authentication Credentials
- **Master Passphrase & Recovery Secret:** Hashed locally with salted PBKDF2 and never transmitted anywhere.
- **Biometric Unlock (`USE_BIOMETRIC`):** Handled entirely by Android's system `BiometricPrompt`. AranSafe never accesses, reads, or stores your fingerprint or face biometric data.
- **Screen Protection:** Uses Android's `FLAG_SECURE` to help block screenshots and screen recording while enabled.

### C. Optional Google Sign-In (Firebase Authentication)
If you choose **Continue with Google**, AranSafe uses **Firebase Authentication** and **Android Credential Manager** to sign you in. In that case:
- Your Google **email address** and **display name** are processed by Google/Firebase solely to authenticate and identify your backup account in the app.
- Your vault documents, attachments, master passphrase, and recovery secret are **not** uploaded to Firebase.
- You can use **Use Offline Only** to skip Google Sign-In entirely.

### D. Automatic Encrypted Google Drive Backups & Family Sharing (`drive.file` scope)
If you connect Google Drive and enable **Automatic Daily Backup**, AranSafe uses the non-sensitive Google Drive **`drive.file`** API scope and Android **`WorkManager`** to:
- Automatically create and update an AES-256-GCM passphrase-encrypted backup file (`AranSafe/AranSafe_AutoBackup.vault`) inside **your own Google Drive** (respecting your Wi-Fi Only preference).
- Allow you to **grant or revoke read-only access** to that encrypted backup file for family members' email addresses directly inside the app via Google Drive's Permissions API.
- **No developer servers ever touch or store your backup files.** AranSafe only ever accesses files it creates itself (`drive.file` scope), and cannot decrypt your `.vault` backup without your recovery passphrase.

You can also manually export an encrypted `.vault` file locally via Android's system file picker anytime.

### E. Document Scanning (Google ML Kit Document Scanner)
When you use **Scan PDF**, scanning is performed using Google Play Services' **ML Kit Document Scanner** on your device. Scanned PDFs are immediately imported into AranSafe's encrypted app-private storage.

### F. IFSC Code Lookup (`INTERNET` Permission)
When you enter an 11-character Indian **IFSC code** while adding a bank account, AranSafe sends **only the public IFSC code** over HTTPS to Razorpay's public IFSC lookup endpoint (`https://ifsc.razorpay.com/{IFSC}`) to automatically identify the bank name and branch.
- No account number, holder name, or personal information is ever sent in this request.
- If you are offline, AranSafe falls back to local 4-letter bank prefix detection.

---

## 3. Permissions Used

| Permission | Purpose |
| --- | --- |
| `USE_BIOMETRIC` | Optional fingerprint/biometric unlock processed locally by Android |
| `INTERNET` | Optional Google Sign-In (Firebase Auth), ML Kit scanner components, and public IFSC bank/branch lookup |

AranSafe does **not** request broad storage, contacts, SMS, call log, or location permissions. File imports and backups use Android's privacy-friendly system document picker.

---

## 4. Data Sharing & Third-Party Services

We do **not** sell, trade, or share your vault data with advertisers, data brokers, or analytics networks. The app uses only the following trusted third-party services when you trigger the corresponding features:

- **Google Firebase Authentication & Credential Manager** (optional Google Sign-In) — [Google Privacy Policy](https://policies.google.com/privacy)
- **Google Play Services / ML Kit Document Scanner** (multi-page PDF scanning) — [ML Kit Terms & Privacy](https://developers.google.com/ml-kit/terms)
- **Razorpay Public IFSC API** (`ifsc.razorpay.com`, public bank branch lookup only)

---

## 5. Data Retention & Account Deletion

You are in complete control of your **AranSafe** (`com.mrwhiz.aransafe`, by **MrWhiz**) data:

### Delete Local Data (No Account Deletion Required)
- **Delete individual records:** Open any document, card, account, or note and tap **Delete**. This removes it immediately and permanently from your device.
- **Delete the entire local vault:** Go to **Settings → Data Management → Delete Local Vault**. This immediately and permanently erases all local records, encrypted attachments, family member labels, reminder schedules, and settings from your device.
- **Uninstalling the app:** Immediately removes all app-private encrypted data from your device.
- **External backups:** Any `.vault` backup files stored in your Google Drive (`AranSafe/AranSafe_AutoBackup.vault`) or device storage remain under your control and can be deleted manually from your Google Drive.

### Request Account & Associated Data Deletion
If you signed in with Google (Firebase Authentication) and want your **AranSafe** account record deleted:
1. Send an email to **`mr.whiz1986@gmail.com`** from the Google account you used to sign in.
2. Use the subject line: **`AranSafe Account Deletion Request`**.
3. We will delete your Firebase Authentication record (email address, display name, and user ID) within **7 business days** and confirm by email.

- **Data deleted:** Firebase Authentication record (email, display name, user ID) and, if you delete your local vault, all local records and attachments.
- **Data kept / retention period:** We retain **zero** vault documents, attachments, or personal data on developer servers. After your deletion request is processed, no account data is retained beyond standard email correspondence logs (deleted upon completion).

---

## 6. Data Security

AranSafe applies multiple layers of security to protect your information:
- Hardware-backed **Android Keystore** with **AES-256-GCM** encryption for stored records and attachments
- Salted **PBKDF2** hashing for your master passphrase and recovery secret
- Passphrase-encrypted **AES-256-GCM** `.vault` backup archives
- Android automatic cloud backup disabled (`android:allowBackup="false"`) so unencrypted app data is not automatically mirrored
- Optional **Screen Protection** (`FLAG_SECURE`) and configurable **Auto-Lock Timer**

No security method is 100% immune to risk; please keep your device lock, master passphrase, and recovery secret safe.

---

## 7. Children's Privacy

AranSafe is not intended for children under the age of 13. While adult users may organize their own family's records (such as children's birth certificates or school records) inside their personal encrypted vault, we do not knowingly collect personal information directly from children under 13.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time as we add features or update compliance requirements. Any changes will be reflected by updating the **Last Updated** date at the top of this document.

---

## 9. Contact Us

If you have any questions, concerns, or data deletion requests regarding this Privacy Policy or **AranSafe**, please contact:

- **Developer:** MrWhiz
- **Email:** `mr.whiz1986@gmail.com`
- **App Package:** `com.mrwhiz.aransafe`
