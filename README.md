# 🔐 PGP Studio — Complete User Guide & README

---

## 📘 Table of Contents

1. [What is PGP Studio?](#what-is-pgp-studio)
2. [Getting Started (quick walkthrough)](#getting-started)
3. [Key Management](#key-management)
   - Generate a new key pair
   - Import existing keys
   - Export & save keys
4. [Encryption & Decryption](#encryption--decryption)
   - Encrypt a message
   - Decrypt a message
5. [Digital Signatures](#digital-signatures)
   - Sign a message (cleartext)
   - Verify a signature
6. [Security Best Practices](#security-best-practices)
7. [Troubleshooting](#troubleshooting)
8. [Technical Details](#technical-details)
9. [License & Credits](#license--credits)

---

## What is PGP Studio?

PGP Studio is a **fully self-contained, offline‑capable web application** that implements the **OpenPGP standard** (RFC 9580 / RFC 4880).  
It allows you to:

- 🔑 **Generate** RSA 4096‑bit key pairs with an optional passphrase  
- 📥 **Import** existing public or private keys (armored ASCII format)  
- 📤 **Export** your keys to secure `.asc` files  
- 🔒 **Encrypt** messages using any public key  
- 🔓 **Decrypt** messages using your private key (and passphrase if set)  
- ✍️ **Sign** text messages (cleartext signatures)  
- ✅ **Verify** digital signatures to ensure authenticity  

**Everything is executed locally** using the audited [OpenPGP.js](https://openpgpjs.org/) library (v5.11).  
No data is ever sent to a remote server – you can even disconnect from the internet after loading the page.

---

## Getting Started

### 1. Open the tool
Just open the HTML file in any modern browser (Chrome, Firefox, Edge, Safari).  
No installation, no dependencies – the cryptographic library loads from a CDN automatically.

### 2. Generate your identity (recommended)
- Type your name and email in the **User ID** field (e.g., `Alice <alice@example.com>`).
- Set a strong **passphrase** (highly recommended).
- Click **✨ Generate new key pair**.
- The status indicator will turn 🟢 green, meaning keys are loaded.

### 3. Export & save your keys
- Click **📄 Public key** to download the file `publickey.asc`.  
  (Give this to anyone who wants to send you encrypted messages.)
- Click **🔒 Private key** to save `privatekey.asc`.  
  **⚠️ Keep this file absolutely secret!** Store it on a secure device.

---

## Key Management

### Generate a new key pair
- **Algorithm:** RSA, 4096‑bit (strong, widely supported)
- **Passphrase:** Optional but strongly encouraged.  
  It protects your private key in case someone steals the file.

The passphrase is **never stored** in the page permanently – you will need to remember it for decryption and signing operations.

### Import existing keys
You can import keys you already own (for example from GnuPG, Kleopatra, or another PGP tool):

1. Click **📥 Import public key** or **🔐 Import private key**.
2. Paste the entire **armored block**, starting with `-----BEGIN PGP PUBLIC KEY BLOCK-----` (or `PRIVATE KEY`).
3. For private keys: you will be prompted for the corresponding passphrase.

After a successful import, the public key is automatically extracted from the private key (if possible).

### Export keys
- **Public key** → share with contacts, publish on keyservers, or embed in your email signature.
- **Private key** → **export only for backup**. Store it encrypted on a USB drive or a password manager. Never share it.

---

## Encryption & Decryption

### Encrypt a message

1. Make sure you have the **recipient's public key** (ask them to export it).
2. Paste that key into the **“Recipient's public key”** text area.
3. Write your secret message in the **“Plaintext message”** field.
4. Click **🔐 Encrypt**.
5. The PGP‑encrypted block appears in the output field.  
   Copy and send it via email, chat, or any unsafe channel – only the owner of the matching private key can read it.

> 💡 *You can also encrypt a message for yourself* if you paste your own public key. This is useful for securely storing notes.

### Decrypt a message

1. Make sure your **private key is loaded** (generated or imported).
2. Paste the encrypted PGP message into the **“Encrypted PGP message”** field.
3. Click **🔓 Decrypt**.
4. If your private key is passphrase‑protected, the passphrase is automatically used (you already provided it when importing/generating).  
   If the passphrase is wrong, decryption fails.
5. The plaintext message appears in the result area. Press **📋 Copy result** to copy it.

---

## Digital Signatures

A digital signature proves that a message was written by you and has not been altered.

### Sign a message (cleartext)

1. Ensure your **private key is loaded**.
2. Write your message in the **“Message to sign”** field.
3. Click **🖊️ Sign (cleartext)**.
4. The output contains your original text followed by a `-----BEGIN PGP SIGNATURE-----` block.  
   This signed message can be verified by anyone who has your public key.

### Verify a signature

1. Paste the **entire signed message** (including the signature block) into the **“Signature / signed message”** field.
2. If the sender’s public key is already loaded in the tool, verification uses it automatically.  
   *Otherwise, you must first import their public key.*
3. Click **✅ Verify signature**.
4. A pop‑up will tell you:
   - ✅ **Signature verified** → the message is authentic and unmodified.
   - ❌ **Verification failed** → the message was tampered with, or you used the wrong public key.

---

## Security Best Practices

| Practice | Why |
|----------|-----|
| **Always use a strong passphrase** | Protects your private key file if it ever leaks |
| **Never share your private key** | Anyone with your private key can impersonate you |
| **Export keys as armored `.asc` files** | Human‑readable format, easier to backup |
| **Store private key offline** | USB drive or hardware token; not in cloud storage |
| **Verify key fingerprints** | If exchanging keys by hand, compare fingerprints to prevent man‑in‑the‑middle |
| **Use the tool offline** | After the page loads, you can disconnect from the internet for maximum security |
| **Clear browser cache after use** | Optional, especially on public computers |

---

## Troubleshooting

### “Decryption failed: Session key decryption failed”
- You are likely using the wrong private key, or the passphrase is incorrect.
- Make sure the encrypted message was created for **your** public key.

### “Signing failed: Private key is not decrypted”
- Your private key is passphrase‑protected. Provide the correct passphrase when importing or set it in the passphrase field before generating.

### “Verification error”
- The signed message might have been altered.
- Or, you do not have the **signer’s public key** loaded. Import it first.

### Keys seem not recognized
- Keys must be in **ASCII‑armored format** (`-----BEGIN PGP …-----`).  
  If you only have the raw binary key, use a tool like `gpg --export --armor` to convert it.

### Browser compatibility
- The tool uses modern `crypto.subtle` APIs. It works on all evergreen browsers.  
- **IE11 is not supported.**

---

## Technical Details

- **Library:** [OpenPGP.js v5.11.1](https://github.com/openpgpjs/openpgpjs) (audited, fully compliant)
- **Key type:** RSA 4096‑bit (configurable in code if needed)
- **Symmetric encryption:** AES‑256 (default in OpenPGP.js v5)
- **Hash algorithm:** SHA‑256
- **Signature format:** Cleartext (readable message + signature block)
- **Data flow:** All cryptographic operations run in the browser’s JavaScript engine.  
  **No telemetry, no external calls (except CDN on first load).**

---

## Credits

- **DeepSeek**
- **OpenPGP.js** – GNU Lesser General Public License (LGPL) v3.0.
- No warranty – use at your own risk.

---

# This code was generated using DeepSeek, It is not mine.
