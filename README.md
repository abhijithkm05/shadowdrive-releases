# ShadowDrive Local Vault — Official Releases

Download the latest Windows x64 installer and verify checksums on the [Releases page](https://github.com/abhijithkm05/shadowdrive-releases/releases) or at [https://shadowdrive-vault.vercel.app](https://shadowdrive-vault.vercel.app).

## Verify Download Integrity (PowerShell)
```powershell
Get-FileHash .\ShadowDrive-Local-Vault-1.1.0-x64-setup.exe -Algorithm SHA256
```

Compare the output against the `.sha256` file attached to each release before running the installer.

## Architecture Highlights
- **Zero-Knowledge Encryption:** 4 MiB AES-256-GCM chunks (`ring 0.17`), Argon2id KDF, local SQLCipher v4 catalog.
- **Offline Ed25519 Licensing:** 2 linked Google Drive remotes forever free; Pro Lifetime unlocks unlimited accounts with zero phone-home telemetry.
