# Measure Desktop: downloads

**Learn to Earn.** Measure Desktop (before: the AuditCrowd Launcher) is the desktop app for AuditCrowd and ZeroBias: your tasks, your Measure node, AuditCrowd and the Gamified games in panes that follow one task and one clock, with reports and tools over ZeroBias and your Measure node. Source: `auditcrowd/-Launcher`. This repository only hosts the builds, for now.

## Latest: 0.6.0

| | |
| --- | --- |
| Windows 10/11, 64-bit | [AuditCrowd-Launcher-Setup-0.6.0.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.6.0/AuditCrowd-Launcher-Setup-0.6.0.exe) (110 MB) |
| Launcher + Measure node, one setup | [AuditCrowd-Setup-0.6.0.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.6.0/AuditCrowd-Setup-0.6.0.exe) (145 KB; fetches the launcher above and ZeroBias's node image, checking each, and asks for admin rights for Measure) |
| Release | [v0.6.0](https://github.com/auditcrowd/-Launcher-files/releases/tag/v0.6.0) |
| SHA-256 | `58a333a21e72baa6404089193d3d03bc6b7fe5b116aa77a1b8e050afd5990863` |
| SHA-512 (base64) | `lmxsG0kcV+tZF7ab3IzlDUHqCAotrrd2RX9cRsBrjtwgGaYppuJuZq5zu8d7aw57DZMXAAmHK2wp8sZoNBXlkQ==` |
| Signed by | Gabriel Osinaga, certificate thumbprint `AD747D8AC426B44B2A8F96C076FD1622DF7D5505`, valid until 2027-12-07 |

The installer is larger than GitHub's 100 MB file limit, so it is a release asset, not a file in this repository. `launcher.json` describes the latest build for the AuditCrowd site's /download page.

## Check what you downloaded

```powershell
Get-FileHash .\AuditCrowd-Launcher-Setup-0.6.0.exe -Algorithm SHA256        # must equal the SHA-256 above
(Get-AuthenticodeSignature .\AuditCrowd-Launcher-Setup-0.6.0.exe).SignerCertificate.Thumbprint
```

**About the signature.** This build is signed with a temporary, **self-signed** certificate in Gabriel Osinaga's name (`certs/gabriel-osinaga-code-signing-ad747d8a.cer`). It proves the file has not changed since it was signed, if the thumbprint matches the one above. Windows does not know this certificate, so `Get-AuthenticodeSignature` reports the chain as untrusted, SmartScreen warns ("More info → Run anyway") and the publisher may show as unknown. A certificate from a public certificate authority will replace it; there is nothing to install on your side.

## Files here

- `launcher.json`: the manifest (version, URL, size, hashes, signer).
- `SHA256SUMS.txt`: SHA-256 of every release asset.
- `certs/`: the public half of the signing certificate, for checking signatures. No private key is ever stored here.
