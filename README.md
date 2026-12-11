# NoctNode documentation / 星夜算力文档

Bilingual documentation for NoctNode accounts, CPU and GPU instances, SSH, billing, the AI assistant, administration, and the public API. This repository is the source for the public Mintlify site.

星夜算力的公开中英文文档，包括账号安全、CPU 与 GPU 实例、SSH、计费、AI 助手、平台管理和 API。

## Local preview / 本地预览

Run these commands from the directory that contains `docs.json`:

```sh
npx mint@latest dev
npx mint@latest validate
npx mint@latest broken-links
```

Chinese pages use the root locale. Keep English counterparts under `en/` with matching paths. New pages should be listed under the corresponding language groups in `docs.json`.

中文页面放在根语言目录，英文版本在 `en/` 下使用相同的路径。新增页面时，同时更新 `docs.json` 里的两种语言导航。
