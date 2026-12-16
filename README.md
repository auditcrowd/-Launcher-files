# AuditCrowd Launcher: downloads

**Learn to Earn.** The AuditCrowd Launcher is the desktop app for AuditCrowd and ZeroBias: your tasks, your WAIDE node, AuditCrowd and the Gamified games in panes that follow one task and one clock, with reports and tools over ZeroBias and your WAIDE node. Source: `auditcrowd/-Launcher`. This repository only hosts the builds, for now.

## Latest: 0.5.0

| | |
| --- | --- |
| Windows 10/11, 64-bit | [AuditCrowd-Launcher-Setup-0.5.0.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.0/AuditCrowd-Launcher-Setup-0.5.0.exe) (108 MB) |
| Launcher + WAIDE node, one setup | [AuditCrowd-Setup-0.5.0.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.0/AuditCrowd-Setup-0.5.0.exe) (126 KB; fetches the launcher above and ZeroBias's node image, checking each, and asks for admin rights for WAIDE) |
| Release | [v0.5.0](https://github.com/auditcrowd/-Launcher-files/releases/tag/v0.5.0) |
| SHA-256 | `e213e2d133852c95bafb871cc979c7f64b3c7aca7d40df1619147be19449b4af` |
| SHA-512 (base64) | `bN/IzH/q4fw4TkXCOskhj+cEtiW68FAzbGxc4mumQpbTTx41eUBXQEAzZCabgoLTURP3/65n2aLb/KY4JUoNaQ==` |
| Signed | no |

The installer is larger than GitHub's 100 MB file limit, so it is a release asset, not a file in this repository. `launcher.json` describes the latest build for the AuditCrowd site's /download page.

## Check what you downloaded

```powershell
Get-FileHash .\AuditCrowd-Launcher-Setup-0.5.0.exe -Algorithm SHA256        # must equal the SHA-256 above
(Get-AuthenticodeSignature .\AuditCrowd-Launcher-Setup-0.5.0.exe).SignerCertificate.Thumbprint
```

## Files here

- `launcher.json`: the manifest (version, URL, size, hashes, signer).
- `SHA256SUMS.txt`: SHA-256 of every release asset.
- `certs/`: the public half of the signing certificate, for checking signatures. No private key is ever stored here.
