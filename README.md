# NoctNode documentation / 星夜算力文档

Bilingual documentation for NoctNode accounts, CPU and GPU instances, SSH, billing, the AI assistant, local AI agents, the Console API, and model inference. This repository is the source for the public Mintlify site.

星夜算力的公开中英文文档，包括账号安全、CPU 与 GPU 实例、SSH、计费、NoctNode AI、本机 AI Agent 接入、控制台 API 和模型推理。

## API endpoints / 接口地址

| API | Base URL / 基础地址 | Reference / 参考 |
| --- | --- | --- |
| Console / 账号与算力 | `https://console.noctnode.com/api/v1` | [中文](reference/api.mdx) · [English](en/reference/api.mdx) |
| Models / 模型推理 | `https://api.noctnode.com/v1` | [中文](reference/model-api.mdx) · [English](en/reference/model-api.mdx) |

For the Anthropic SDK, use `https://api.noctnode.com`. Anthropic SDK 会自动追加 `/v1/messages`，基础地址只填域名和协议。

## Local preview / 本地预览

Run these commands from the directory that contains `docs.json`:

```sh
npx mint@latest dev
npx mint@latest validate
npx mint@latest broken-links
```

Chinese pages use the root locale. Keep English counterparts under `en/` with matching paths. New pages should be listed under the corresponding language groups in `docs.json`.

中文页面放在根语言目录，英文版本在 `en/` 下使用相同的路径。新增页面时，同时更新 `docs.json` 里的两种语言导航。
