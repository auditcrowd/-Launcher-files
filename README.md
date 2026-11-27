# AuditCrowd Launcher: downloads

**Learn to Earn.** The AuditCrowd Launcher is the desktop app for AuditCrowd and ZeroBias: your tasks, your WAIDE node, AuditCrowd and the Gamified games in panes that follow one task and one clock, with reports and tools over ZeroBias and your WAIDE node. Source: `auditcrowd/-Launcher`. This repository only hosts the builds, for now.

## Latest: 0.4.0

| | |
| --- | --- |
| Windows 10/11, 64-bit | [AuditCrowd-Launcher-Setup-0.4.0.exe](https://github.com/auditcrowd/-Launcher-files/releases/download/v0.4.0/AuditCrowd-Launcher-Setup-0.4.0.exe) (108 MB) |
| Release | [v0.4.0](https://github.com/auditcrowd/-Launcher-files/releases/tag/v0.4.0) |
| SHA-256 | `a5939a919ea31144fe6a8aa69032eb3c81e385c61807c5dbb5015ebc3d0b5e23` |
| SHA-512 (base64) | `Jl8MwXCv9ZrAcdpR2nERYqEuOi/FGPiq996Sfjem7KhfKZiLDrZCHPOAvLkdewWyacHYoVmRquX4dFJ0iX5h4A==` |
| Signed by | Gabriel Osinaga, certificate thumbprint `962C5F94874DED1067D5B8218DEF97FA89BFD618`, valid until 2027-11-27 |

The installer is larger than GitHub's 100 MB file limit, so it is a release asset, not a file in this repository. `launcher.json` describes the latest build for the AuditCrowd site's /download page.

## Check what you downloaded

```powershell
Get-FileHash .\AuditCrowd-Launcher-Setup-0.4.0.exe -Algorithm SHA256        # must equal the SHA-256 above
(Get-AuthenticodeSignature .\AuditCrowd-Launcher-Setup-0.4.0.exe).SignerCertificate.Thumbprint
```

**About the signature.** This build is signed with a temporary, **self-signed** certificate in Gabriel Osinaga's name (`certs/gabriel-osinaga-code-signing.cer`). It proves the file has not changed since it was signed, if the thumbprint matches the one above. Windows does not know this certificate, so `Get-AuthenticodeSignature` reports the chain as untrusted, SmartScreen warns ("More info → Run anyway") and the publisher may show as unknown. A certificate from a public certificate authority will replace it; there is nothing to install on your side.

## Files here

- `launcher.json`: the manifest (version, URL, size, hashes, signer).
- `SHA256SUMS.txt`: SHA-256 of every release asset.
- `certs/`: the public half of the signing certificate, for checking signatures. No private key is ever stored here.
