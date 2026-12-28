# Local legacy SDK downloads

This folder is a local-only cache. The repository ignores `.exe`, `.iso`, and `.msi` files; do not force-add or redistribute these Microsoft installers.

These packages were downloaded from Microsoft's official website, as confirmed by the user, and are preserved for reference. Microsoft warns that unserviced legacy installers may be vulnerable to CVE-2024-29187. Do not install them on a production system.

| Package | Local file | Size | SHA-256 | Contents |
| --- | --- | ---: | --- | --- |
| Windows 8 SDK | `WindowsSDK-8.0-sdksetup.exe` | 991,536 bytes | `412b16fe0268b3271902bb450ca412e4f074278c30dcaec7ab762662ace80262` | Microsoft web-setup bootstrapper |
| Windows 8.1 SDK | `WindowsSDK-8.1-sdksetup.exe` | 998,056 bytes | `5107822a5a99bcdef4c7b7c7eea218425692f0185750b0d4fafd441034a7486b` | Microsoft web-setup bootstrapper |
| Windows Phone SDK 7.1.1 | `WindowsPhoneSDK-7.1.1-update.exe` | 304,737,408 bytes | `99082cbf1bf3ac08119446c85803a242d1ed147985e1fd916e54238d4e2c03c5` | Microsoft update package; requires the base SDK |
| Windows Phone SDK 7.1 base installer | `WPSDKv71_en1.iso` | 765,648,896 bytes | `fec562ff979752e9d2e00b2cc8f532dc25f5caca2d074cacbcab30db1111db2e` | UDF label `WPSDKV71_EN`; all 14 contained EXEs have valid Microsoft Authenticode signatures; ISO hash not independently matched |
| Windows Phone SDK 8.0 / 8.1 tools bootstrapper | `Windows Phone 8.1 development tools.exe` | 217,232 bytes | `9e014ddbb9c59a700a66c233b79ff64a35805d027451a7a74292ac1b88477fef` | Microsoft Authenticode signature valid; identical to the supplied `Windows Phone SDK 8.0.exe` |
| Windows Phone 8.1 Update 1 emulators | `Windows Phone 8.1 Emulators.exe` | 1,303,808 bytes | `bf5ba1ac4ec595d3ccea12867ebecc5bd6212895e36170c091473fb8eb731e73` | Microsoft Authenticode signature valid |
| Windows Phone SDK 8.0 Update 3 emulators | `Windows Phone SDK 8.0 Update 3 Emulators.msi` | 988,782,592 bytes | `fdc4dddb877b95a8edf59ce173ea654929955e4a4d7916642d6fce887aa33d45` | Microsoft Authenticode signature valid; identical to the supplied `Windows Phone SDK 8.0 Update for Windows Phone 8.0.10322.msi` |
| Windows Phone SDK update for Windows Phone 7.8 | `Windows Phone SDK Update for Windows Phone 7.8.exe` | 1,160,280 bytes | `67cdb848317101d62d9cb5449fc762efde3b2c519f821772878f374ec7a61c35` | Microsoft Authenticode signature valid |
| Windows Phone SDK 8.0 English DVD ISO | `wpsdkv80_enu1.iso` | 1,721,982,976 bytes | `a33244ddd3dcfc731763f23159d36a77c96a870cea03f0fd88f9ab52d397ce8a` | User-confirmed Microsoft download; hash differs from the RG-Adguard record |
| Windows Phone 8.1 SDK Update 1 | `windowsphone81sdkupdate1.iso` | 986,316,800 bytes | `ce5cba83133aa71c58353fd9e34ae143555adf78cb200f7ec77217a77b5d244d` | User-confirmed Microsoft download; hash recorded |

The supplied Windows 8 SDK setup, Windows 8.1 SDK setup, and Windows Phone SDK 7.1.1 update replaced the byte-identical cached files. The two differently named Windows Phone SDK 8.0 emulator MSI files and the two Windows Phone SDK 8.0 / 8.1 bootstrapper files are also byte-identical within the supplied folder, so one copy of each is retained.

Authenticode signatures were verified for the `.exe` and `.msi` files and the 14 EXEs inside the Windows Phone SDK 7.1 ISO. ISO SHA-256 values are recorded; the Windows Phone SDK 7.1 ISO checksum was not matched to an independently published Microsoft checksum.

See [`../catalog.json`](../catalog.json) for the Microsoft source links and recorded hashes.
