# Aureum Vault

**Your secrets, beautifully kept.**

A fully client-side, zero-server password manager with Art Nouveau design. All encryption happens in your browser — no data ever leaves your device.

![Art Nouveau Password Manager](https://img.shields.io/badge/Encryption-AES--256--GCM-gold) ![Zero Server](https://img.shields.io/badge/Server-None-green) ![GitHub Pages](https://img.shields.io/badge/Hosted-GitHub%20Pages-blue)

## Features

- **AES-256-GCM Encryption** via Web Crypto API with PBKDF2 key derivation (600,000 iterations)
- **Three entry types**: Website logins, Credit/Debit cards, Secure notes
- **Password Generator** with configurable length, character sets, and strength meter
- **Clipboard Management** with auto-clear countdown (configurable 15s–90s)
- **Search & Filter** by type, category, tags, or free-text search
- **Categories & Tags** for organizing 100+ entries
- **Favorites** for quick access to frequently used credentials
- **Import/Export** — encrypted JSON backup or plaintext CSV
- **Configurable Auto-lock** (1 min to never)
- **Art Nouveau Design** — Playfair Display, Lora, warm golds, organic curves

## Security Model

| Layer | Implementation |
|-------|---------------|
| Key Derivation | PBKDF2, 600,000 iterations, SHA-256, random 128-bit salt |
| Encryption | AES-256-GCM with random 96-bit IV per operation |
| Storage | Encrypted blob in localStorage; master password never stored |
| Session | Decrypted data lives only in JS memory; wiped on lock/close/timeout |
| Clipboard | Auto-cleared after configurable timeout |

**Your master password is never stored anywhere.** If you forget it, your data cannot be recovered. Use the optional password hint and keep encrypted backups.

## Setup

### GitHub Pages (Recommended)

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your vault will be live at `https://yourusername.github.io/aureum-vault/`

### Local

Simply open `index.html` in any modern browser. No server needed.

## Browser Support

Chrome 90+, Firefox 90+, Edge 90+, Safari 15+

## Tech Stack

- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript
- **Web Crypto API** for all cryptographic operations
- **Google Fonts** — Playfair Display, Lora, JetBrains Mono
- **localStorage** for encrypted data persistence (~5–10MB capacity)

## File Structure

```
aureum-vault/
├── index.html     ← The entire application (single file)
└── README.md      ← This file
```

## License

MIT — Use freely, keep securely.
