# Hướng dẫn tìm mod / Mod search integration guide

## Tiếng Việt

`sources.json` là danh mục schema 1. `type` là `api` hoặc `web` **theo cách launcher hiện sử dụng**; `api: null` nghĩa là mở website. `apiKeyRequired` nói về tìm kiếm qua API; tải tệp có thể có yêu cầu khác. `nsfw: null` nghĩa là chưa xác minh, không có nghĩa là không có nội dung người lớn. `games` chỉ chứa các ánh xạ đã biết; rỗng không có nghĩa là site không hỗ trợ game. Không tự suy đoán ID.

Trong `extension.json`, dùng khối `search` đã được launcher hỗ trợ:

```json
{
  "id": "gi",
  "search": {"gamebanana": 8552, "nexus": "genshinimpact", "curseforge": 0}
}
```

`search.modrinth` là từ khóa, `search.thunderstore` là slug cộng đồng, `search.steamWorkshop` là AppID; `search.web` là mảng mã nguồn web như `gta5mods`. Tra cứu [hướng dẫn extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md) để biết các điều kiện hiển thị. Danh mục không biến một website thành API hay tự thêm backend mới. Launcher 0.0.8 chưa đọc danh mục này; tích hợp 0.0.9 đang phát triển.

Ví dụ LoL: `"search": {"nexus": "leagueoflegends", "web": ["runeforge"]}`. Với nguồn `web`, giá trị `games` là mã nguồn để khai báo trong `search.web`, không phải category API.

Tôn trọng điều khoản, xác thực và giới hạn của từng nguồn; không vượt Cloudflare/CAPTCHA, không tự xác nhận độ tuổi và không ghi khóa API vào danh mục.

## English

`sources.json` is a schema-1 data catalog. `type` describes the launcher's current `api` or browser-only `web` integration; `api: null` means open the website. `apiKeyRequired` applies to API search, not necessarily downloads. `nsfw: null` means unknown, not that adult content is absent. `games` contains known mappings only; an empty map does not mean the site lacks support. Do not invent IDs.

Use the existing extension `search` object, as in the example above. `search.modrinth` is a query, `search.thunderstore` a community slug, `search.steamWorkshop` an app ID and `search.web` a list of supported web-source IDs. See the [extension guide](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md) for availability rules. Catalog data cannot create an API integration. Launcher 0.0.8 does not read this catalog; 0.0.9 integration is in development.

For LoL use `"search": {"nexus": "leagueoflegends", "web": ["runeforge"]}`. For a `web` source, a `games` value identifies the source for `search.web`, not an API category.

Respect site terms, authentication and rate limits. Do not bypass Cloudflare or CAPTCHA, assert the user's age, or commit API keys.
