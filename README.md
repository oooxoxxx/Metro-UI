# Metro UI — Microsoft Design Archive
# Metro UI — Microsoft 設計資源典藏

**EN** · This project is specifically about Microsoft's Metro design language and its Windows 8 / Windows Store / Windows Phone 7–8 era — not a general Windows or modern Fluent UI library. It preserves the era's design documentation and SDK installers that Microsoft no longer ships, and publishes a browsable directory of everything.

**繁中** · 本專案聚焦 Microsoft 的 Metro 設計語言與其 Windows 8 / Windows Store / Windows Phone 7–8 時代——並非一般的 Windows 或現代 Fluent UI 資源庫。保存該時代微軟已不再提供的設計文件與 SDK 安裝檔，並提供可瀏覽的資源目錄。

## 🌐 Live site / 網站

- **GitHub Pages**: <https://oooxoxxx.github.io/Metro-UI/> (bilingual / 雙語：中文 · English)
- **GitLab Pages** (mirror / 鏡像): <https://188800.gitlab.io/Metro-UI/>

## 📦 What's in this repository / 儲存庫內容

| Path / 路徑 | Contents / 內容 |
| --- | --- |
| [`index.html`](index.html) | Bilingual (繁中/EN) landing page — browsable directory of all resources. 雙語首頁，所有資源的瀏覽目錄。 |
| [`resources/windows-design-guides/`](resources/windows-design-guides/) | Microsoft-authored Metro-era PDFs and the offline Windows Phone 8 design library (~84 MB). 微軟官方 Metro 時代 PDF 與離線 Windows Phone 8 設計文件庫。 |
| [`resources/windows-8-development-archive/`](resources/windows-8-development-archive/) | Full offline snapshot of the Windows 8 / Windows Phone 8 development documentation (26,500+ files, ~671 MB). Windows 8 / Windows Phone 8 開發文件的完整離線快照。 |
| [`resources/legacy-sdk-downloads/`](resources/legacy-sdk-downloads/) | Legacy Windows/Phone SDK installers. **Large files (>100 MB) are stored via Git LFS** and are also published as [GitHub Release assets](https://github.com/oooxoxxx/Metro-UI/releases/tag/sdk-archives). 舊版 SDK 安裝檔，大檔以 Git LFS 儲存，並發佈於 GitHub Release。 |
| [`resources/catalog.json`](resources/catalog.json) | Machine-readable list of sources and archived documents. 可程式化讀取的來源與典藏清單。 |
| [`resources/README.md`](resources/README.md) | Provenance, SHA-256 checksums and caveats for every installer. 每個安裝檔的來源、雜湊值與注意事項。 |

## ⬇️ SDK installer downloads / SDK 安裝檔下載

All 10 installers (~4.5 GB total) are attached to the [`sdk-archives`](https://github.com/oooxoxxx/Metro-UI/releases/tag/sdk-archives) release — direct links, no size or bandwidth quota:

全部 10 個安裝檔（約 4.5 GB）附於 [`sdk-archives`](https://github.com/oooxoxxx/Metro-UI/releases/tag/sdk-archives) Release——直連下載，無容量與頻寬配額：

- Windows 8 / 8.1 SDK web setup (`WindowsSDK-8.0-sdksetup.exe`, `WindowsSDK-8.1-sdksetup.exe`)
- Windows Phone SDK 7.1 base ISO + 7.1.1 Update (`WPSDKv71_en1.iso`, `WindowsPhoneSDK-7.1.1-update.exe`)
- Windows Phone 8.0 / 8.1 tools, emulators and ISOs (`wpsdkv80_enu1.iso`, `windowsphone81sdkupdate1.iso`, `Windows.Phone.SDK.8.0.Update.3.Emulators.msi`, …)

The full file list with SHA-256 checksums is in [`resources/README.md`](resources/README.md). 完整檔案清單與 SHA-256 雜湊請見 [`resources/README.md`](resources/README.md)。

## 🔗 Online references / 線上參考

- [Windows 8 / Windows Phone 8 development archive (Microsoft Learn)](https://learn.microsoft.com/en-us/previous-versions/windows/apps/mt244353%28v%3Dwin.10%29)
- [Windows SDK and Windows Phone SDK downloads archive (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads-archive)
- [Windows Phone 8 design library (offline copy / 離線副本)](resources/windows-design-guides/Windows%20Mobile/Design%20library%20for%20Windows%20Phone%208%20(2015)/hh202915.html)
- [Windows 8 UX guidelines, 2012 (PDF)](resources/windows-design-guides/Windows/Windows%208%20User%20experience%20guidelines%20(2012).pdf)

## 🪞 Mirrors / 鏡像

| Host | Scope / 範圍 |
| --- | --- |
| [GitHub](https://github.com/oooxoxxx/Metro-UI) | Full repo + Pages site + SDK installers via Releases. 完整儲存庫 + 網站 + Release 下載。 |
| [GitLab](https://gitlab.com/188800/Metro-UI) | Full repo including Git LFS objects. 含 Git LFS 物件的完整鏡像。 |

## ⚠️ Notes / 注意事項

**EN** · Historical documents are preserved as Microsoft originals or linked through Microsoft's own archives. Their age and platform scope are identified so Metro-era guidance is not mistaken for current Windows design guidance. Microsoft docs and SDKs remain subject to their respective license terms; unserviced legacy installers may be vulnerable to known CVEs — do not install them on production systems.

**繁中** · 歷史文件以微軟原始版本保存，或經由微軟官方典藏連結。文件年代與平台範圍皆已標明，避免將 Metro 時代的指引誤認為現行 Windows 設計建議。Microsoft 文件與 SDK 仍受各自授權條款約束；未更新的舊版安裝程式可能存在已知 CVE 風險，請勿安裝於正式環境。
