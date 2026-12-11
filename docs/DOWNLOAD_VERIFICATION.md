# Download verification

Download the current Apex Neural Studio Demo v1.0.1 installer from the [official release](https://github.com/markaboucher61-hash/Apex-Neural-Studio/releases/tag/v1.0.1). The original v1.0.0 standalone installer has been retired.

On Windows, open PowerShell in the download directory and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ApexNeuralStudio_v1.0.1_Demo_Setup.exe'
Get-AuthenticodeSignature -LiteralPath '.\ApexNeuralStudio_v1.0.1_Demo_Setup.exe' | Format-List Status, StatusMessage, SignerCertificate
```

Compare the hash with the v1.0.1 installer entry in [SHA256SUMS.txt](../SHA256SUMS.txt) and the digest in the release notes. A matching SHA-256 verifies file integrity against the published release, not publisher identity. Check the Windows signature status separately. Do not bypass security warnings if authenticity cannot be established.
