# AuditCrowd Launcher: downloads

**Learn to Earn.** The AuditCrowd Launcher is the desktop app for AuditCrowd and ZeroBias: your tasks, your WAIDE node, AuditCrowd and the Gamified games in panes that follow one task and one clock, with reports and tools over ZeroBias and your WAIDE node. Source: `auditcrowd/-Launcher`. This repository only hosts the builds, for now.

## Latest: 0.5.2

| | |
| --- | --- |
| Windows 10/11, 64-bit | [AuditCrowd-Launcher-Setup-0.5.2.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.2/AuditCrowd-Launcher-Setup-0.5.2.exe) (108 MB) |
| Launcher + WAIDE node, one setup | [AuditCrowd-Setup-0.5.2.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.2/AuditCrowd-Setup-0.5.2.exe) (133 KB; fetches the launcher above and ZeroBias's node image, checking each, and asks for admin rights for WAIDE) |
| Release | [v0.5.2](https://github.com/auditcrowd/-Launcher-files/releases/tag/v0.5.2) |
| SHA-256 | `54b54d1582467f06a2d8524c6e91d0d528c37ba9bf1c51fb7be9467e91598cc9` |
| SHA-512 (base64) | `wFY0bNxo02m62VbL6hg67V0qmci/uC9na8LT27aQI4IDFD51aI8g5wK99dVkqEegLF/f9k5E1WNLBv1FW8ONZA==` |
| Signed by | Luis Sejas, certificate thumbprint `B3A4DC9568F1A4DE559DEF8769AEEE1E9E15F58F`, valid until 2027-12-16 |

The installer is larger than GitHub's 100 MB file limit, so it is a release asset, not a file in this repository. `launcher.json` describes the latest build for the AuditCrowd site's /download page.

## Check what you downloaded

```powershell
Get-FileHash .\AuditCrowd-Launcher-Setup-0.5.2.exe -Algorithm SHA256        # must equal the SHA-256 above
(Get-AuthenticodeSignature .\AuditCrowd-Launcher-Setup-0.5.2.exe).SignerCertificate.Thumbprint
```

**About the signature.** This build is signed with a temporary, **self-signed** certificate in Luis Sejas's name (`certs/luis-sejas-code-signing-b3a4dc95.cer`). It proves the file has not changed since it was signed, if the thumbprint matches the one above. Windows does not know this certificate, so `Get-AuthenticodeSignature` reports the chain as untrusted, SmartScreen warns ("More info → Run anyway") and the publisher may show as unknown. A certificate from a public certificate authority will replace it; there is nothing to install on your side.

## Files here

- `launcher.json`: the manifest (version, URL, size, hashes, signer).
- `SHA256SUMS.txt`: SHA-256 of every release asset.
- `certs/`: the public half of the signing certificate, for checking signatures. No private key is ever stored here.
