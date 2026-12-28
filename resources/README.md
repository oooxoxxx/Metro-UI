# Metro UI resource archive

This collection is limited to Microsoft's Metro design era: Windows 8 / Windows Store apps and Windows Phone 7/8.

## Preserved Microsoft documents

The archive retains these supplied Microsoft Metro-era PDFs:

- `windows-design-guides/Windows/Windows 8 User experience guidelines (2012).pdf`
- `windows-design-guides/Windows/ms-windows-8-design-guidelines.pdf` — *Windows 8 Design and coding guidelines* (2014, Windows 8.1), supplied by the user.
- `windows-design-guides/Windows Mobile/UI Design and Interaction Guide for Windows Phone 7 (2.0, 2010).pdf`
- `windows-design-guides/Windows Mobile/UI Design and Interaction Guide for Windows Phone 7 Series (pre-release, 2010).pdf`

The Windows Phone 8 offline library at `windows-design-guides/Windows Mobile/Design library for Windows Phone 8 (2015)/` contains 565 archived HTML pages and supporting files. Its pages retain Microsoft Learn/MSDN source metadata. Start at `hh202915.html`; tile references include `jj662929.html`, `jj662925.html`, `jj662924.html`, and `jj662923.html`.

The full Windows 8 development offline archive is available locally at [`windows-8-development-archive/index.html`](windows-8-development-archive/index.html). The supplied archive contains 23,633 pages across 26,552 files (703,904,892 bytes); the user confirms it was downloaded from Microsoft's official website. It is excluded from Git because of its size. Microsoft content remains subject to its own licensing terms.

## Additional Microsoft Metro-era sources

- [Windows 8 development archive](https://learn.microsoft.com/en-us/previous-versions/windows/apps/mt244353%28v%3Dwin.10%29) explicitly covers Windows 8.x and Windows Phone 8.x Windows Runtime apps.
- [Windows SDK downloads archive](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads-archive) links the Windows 8 SDK, Windows Phone 7.1/8.0 SDKs, and legacy emulators. Microsoft warns that these installers are unsupported and may be vulnerable; use the archive for reference and testing only.
- A local-only download cache of Windows 8, Windows 8.1, and Windows Phone SDK installers is documented in [`legacy-sdk-downloads/README.md`](legacy-sdk-downloads/README.md). The `.exe` and `.iso` files are ignored by Git and are not redistributed. The Windows Phone SDK 7.1 base ISO is now saved locally; its 14 contained EXEs have valid Microsoft Authenticode signatures, though the ISO hash was not matched to an official published checksum.
- [rg-adguard Microsoft file catalog](https://files.rg-adguard.net/) is a third-party filename/hash index, not a Microsoft website. Its FAQ says files are downloaded to its own server and may be assembled from original images and SVF patches. Its Windows Phone SDK 8.0 ISO record is retained as discovery metadata; the user-supplied Microsoft download is saved locally, but its SHA-256 differs from the third-party record.
- [Segoe UI font family](https://learn.microsoft.com/en-us/typography/font-list/segoe-ui) and the [Windows 8 font list](https://learn.microsoft.com/en-us/typography/fonts/windows_8_font_list) document the typeface used in Metro-era Windows experiences.

## Scope and rights

The core collection includes Microsoft Metro-era original material and sources hosted by Microsoft. Third-party indexes are listed separately only as discovery aids; they are not treated as official sources or as verified copies.

Microsoft documents, fonts, and SDKs remain subject to their own copyright and license terms. This repository does not grant redistribution rights or recommend installing unsupported SDKs.

See [`catalog.json`](catalog.json) for the full source inventory and [`../index.html`](../index.html) for the browsable directory.
