# Yomi-Game-Mode-Search

Danh mục nguồn tìm mod / Mod search source catalog for Yomi-Game Mod Launcher.

## Nội dung / Contents

- [Giới thiệu / About](#giới-thiệu--about)
- [Bắt đầu / Getting started](#bắt-đầu--getting-started)
- [Sử dụng / Usage](#sử-dụng--usage)
- [Kiểm thử / Tests](#kiểm-thử--tests)
- [Phát hành / Deployment](#phát-hành--deployment)
- [Tác giả / Authors](#tác-giả--authors)
- [Ghi nhận / Acknowledgements](#ghi-nhận--acknowledgements)

## Giới thiệu / About

`sources.json` records the 15 sources already recognized by the launcher, including public API endpoints or browser-only access. It contains no scraping or challenge-bypass code.

## Bắt đầu / Getting started

Read [EXTENSION_SEARCH_GUIDE.md](EXTENSION_SEARCH_GUIDE.md). The launcher integration for this catalog is under development for 0.0.9.

## Sử dụng / Usage

Extensions declare their known game identifiers in `search`; site availability and account requirements vary. The catalog alone does not create new API integrations.

## Kiểm thử / Tests

Validate JSON syntax, unique source IDs, 15 entries and mappings against extension manifests and launcher behavior.

## Phát hành / Deployment

Publish `sources.json` on the default branch. The launcher must validate untrusted data and retain its built-in fallback.

## Tác giả / Authors

Yomi-Project. Each linked source is operated by its respective authors and is subject to its own terms.

## Ghi nhận / Acknowledgements

[Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) · [Yomi-Project website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [License](LICENSE).
