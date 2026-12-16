# AuditCrowd Launcher: downloads

**Learn to Earn.** The AuditCrowd Launcher is the desktop app for AuditCrowd and ZeroBias: your tasks, your WAIDE node, AuditCrowd and the Gamified games in panes that follow one task and one clock, with reports and tools over ZeroBias and your WAIDE node. Source: `auditcrowd/-Launcher`. This repository only hosts the builds, for now.

## Latest: 0.5.3

| | |
| --- | --- |
| Windows 10/11, 64-bit | [AuditCrowd-Launcher-Setup-0.5.3.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.3/AuditCrowd-Launcher-Setup-0.5.3.exe) (108 MB) |
| Launcher + WAIDE node, one setup | [AuditCrowd-Setup-0.5.3.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.5.3/AuditCrowd-Setup-0.5.3.exe) (134 KB; fetches the launcher above and ZeroBias's node image, checking each, and asks for admin rights for WAIDE) |
| Release | [v0.5.3](https://github.com/auditcrowd/-Launcher-files/releases/tag/v0.5.3) |
| SHA-256 | `68bbdbb1abdfaa58da2e2edffe6f80660befa7fcf83e0739859e2d6ad132cc24` |
| SHA-512 (base64) | `G1nzmihK3dbtKzu/hopX7BK6TkTSACh2jBM3ccclj28ay3H09CBE8yGHnyOuCUEw3sbFEuF1eyFQTt98PFarXw==` |
| Signed by | Luis Sejas, certificate thumbprint `B3A4DC9568F1A4DE559DEF8769AEEE1E9E15F58F`, valid until 2027-12-16 |

The installer is larger than GitHub's 100 MB file limit, so it is a release asset, not a file in this repository. `launcher.json` describes the latest build for the AuditCrowd site's /download page.

## Check what you downloaded

```powershell
Get-FileHash .\AuditCrowd-Launcher-Setup-0.5.3.exe -Algorithm SHA256        # must equal the SHA-256 above
(Get-AuthenticodeSignature .\AuditCrowd-Launcher-Setup-0.5.3.exe).SignerCertificate.Thumbprint
```

**About the signature.** This build is signed with a temporary, **self-signed** certificate in Luis Sejas's name (`certs/luis-sejas-code-signing-b3a4dc95.cer`). It proves the file has not changed since it was signed, if the thumbprint matches the one above. Windows does not know this certificate, so `Get-AuthenticodeSignature` reports the chain as untrusted, SmartScreen warns ("More info → Run anyway") and the publisher may show as unknown. A certificate from a public certificate authority will replace it; there is nothing to install on your side.

## Files here

- `launcher.json`: the manifest (version, URL, size, hashes, signer).
- `SHA256SUMS.txt`: SHA-256 of every release asset.
- `certs/`: the public half of the signing certificate, for checking signatures. No private key is ever stored here.
