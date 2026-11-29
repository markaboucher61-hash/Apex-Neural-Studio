# Download verification

Obtain Apex Neural Studio v1.0.0 from the [official release](https://github.com/markaboucher61-hash/Apex-Neural-Studio/releases/tag/v1.0.0).

On Windows, open PowerShell in the download directory and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ApexNeuralStudio_v1.0_Demo_Setup.exe'
Get-AuthenticodeSignature -LiteralPath '.\ApexNeuralStudio_v1.0_Demo_Setup.exe' | Format-List Status, StatusMessage, SignerCertificate
```

Compare the hash with the GitHub release asset digest listed in [SHA256SUMS.txt](../SHA256SUMS.txt). These digests were retrieved from GitHub release metadata, not independently recomputed from downloaded binaries. Computing a hash alone does not establish publisher authenticity. The v1.0.0 installer is not digitally signed, as confirmed by FREEdom ADV. The developer reports that installation completed without Microsoft Defender detections or Windows SmartScreen warnings during developer testing. This is an observed test result, not independent security certification or a guarantee that all Windows configurations will behave identically. A matching SHA-256 digest verifies file integrity against the published release, not publisher identity. Do not bypass security warnings if authenticity cannot be established.
