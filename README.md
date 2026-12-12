# Yomi-Game-Mode-Search

Danh mục nguồn tìm mod / Mod search source catalog for Yomi-Game Mod Launcher.

## Nội dung / Contents

- [Giới thiệu / About](#giới-thiệu--about)
- [Bắt đầu / Getting started](#bắt-đầu--getting-started)
- [Sử dụng / Usage](#sử-dụng--usage)
- [Kiểm thử / Tests](#kiểm-thử--tests)
- [Phát hành / Deployment](#phát-hành--deployment)
- [Xây dựng bằng / Built Using](#xây-dựng-bằng--built-using)
- [Tác giả / Authors](#tác-giả--authors)
- [Ghi nhận / Acknowledgements](#ghi-nhận--acknowledgements)

## Giới thiệu / About

`sources.json` ghi 15 nguồn tìm mod (sheet "Website Game Mod") mà launcher dùng: API công khai (GameBanana, Modrinth, Thunderstore, SpaceDock, ModWorkshop; Nexus/CurseForge cần API key) và trang không có API.

Từ **0.1.0**, trang không có API (ModDB, AyakaMods, Steam Workshop, GTA5-Mods, ModTheSims, Planet Minecraft, Flightsim.to, RuneForge) mở trong **trình duyệt trong app** (WebView2 trên Windows 10+, WebView trên Android): tải mod ngay trong app, app lưu link trang mod + link tải (`.yomi_source.json`, `source_url.txt`). Windows 7/8 vẫn mở trình duyệt ngoài. Không có mã cào dữ liệu hay vượt Cloudflare/CAPTCHA: đây là trình duyệt thật, người dùng tự qua bước kiểm tra nếu có.

`sources.json` lists the 15 mod sources; from 0.1.0 web-only sites open in the in-app browser (WebView2 on Windows 10+, WebView on Android) and downloads go straight into the app with the mod page and download links saved. No scraping or challenge bypass.

## Bắt đầu / Getting started

Đọc [EXTENSION_SEARCH_GUIDE.md](EXTENSION_SEARCH_GUIDE.md). Trong app: **Tìm mod** → chọn game (theo extension đã cài) → chọn nguồn.

## Sử dụng / Usage

Extensions declare their known game identifiers in `search`; site availability and account requirements vary. The catalog alone does not create new API integrations.

## Kiểm thử / Tests

Validate JSON syntax, unique source IDs, 15 entries and mappings against extension manifests and launcher behavior.

## Phát hành / Deployment

Publish `sources.json` on the default branch. The launcher must validate untrusted data and retain its built-in fallback.

## Xây dựng bằng / Built Using

- JSON catalog (`sources.json`, schema 1)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native + Microsoft Edge WebView2 (`src/catalogs.cpp`, `src/search.cpp`, `src/webview.cpp`), Kotlin / Jetpack Compose + Android WebView

## Tác giả / Authors

Yomi-Project. Each linked source is operated by its respective authors and is subject to its own terms. See [CREDITS.md](CREDITS.md) for the full project list.

## Ghi nhận / Acknowledgements

[Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) · [Yomi-Project website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [License](LICENSE).
