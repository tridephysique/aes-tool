# AES-128 Hex Test Tool (ECB / NoPadding)

A small, client-side web tool for testing **AES-128 encryption and decryption**
using **hexadecimal input/output**.

This tool is intended for **diagnostic, educational, and debugging purposes**,
for example when validating automotive **UDS SecurityAccess (0x27)** algorithms
or cross-checking AES implementations between ECU, PC tools, and scripts.

All cryptographic operations run **entirely in the browser**.
No keys or data are sent to the server.

---

## Features

- AES-128 encryption and decryption
- Mode: **ECB**
- Padding: **NoPadding**
- Hex input → hex output (raw bytes, no text encoding)
- Supports multiple AES blocks
- Runs as a static web page (no backend)

---

## Usage

1. Open `index.html` in a browser (or deploy via nginx).
2. Enter a **16-byte key** (32 hex characters).
3. Enter plaintext or ciphertext as hex.
   - Length must be a multiple of **16 bytes** (32 hex chars).
4. Click **Encrypt** or **Decrypt**.

