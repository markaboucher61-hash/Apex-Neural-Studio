# Download verification

Obtain Apex Neural Studio v1.0.0 from the [official release](https://github.com/markaboucher61-hash/Apex-Neural-Studio/releases/tag/v1.0.0).

On Windows, open PowerShell in the download directory and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ApexNeuralStudio_v1.0_Demo_Setup.exe'
Get-AuthenticodeSignature -LiteralPath '.\ApexNeuralStudio_v1.0_Demo_Setup.exe' | Format-List Status, StatusMessage, SignerCertificate
```

Compare the hash with an independently published publisher checksum when available. Computing a hash alone does not establish authenticity. Signing status and reference checksums have not yet been verified for this documentation. Do not bypass security warnings if authenticity cannot be established.
