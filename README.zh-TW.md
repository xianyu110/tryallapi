# TryAllAPI

[English](./README.md) | [简体中文](./README.zh-CN.md) | **繁體中文** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

**OpenAI 相容的多模型 API 閘道** —— 一個 Base URL，300+ 模型（GPT、Claude、Gemini、DeepSeek、Grok、Qwen、Kimi、GPT Image 2.6 等）。

_更新於：2026-12-24（Asia/Shanghai）。_

| | |
|---|---|
| **官網** | [https://tryallapi.com](https://tryallapi.com/) |
| **OpenAI 相容 Base URL** | `https://tryallapi.com/v1` |
| **Chat Completions** | `https://tryallapi.com/v1/chat/completions` |
| **價格頁** | [https://tryallapi.com/pricing](https://tryallapi.com/pricing) |
| **文件** | [https://docs.tryallapi.com](https://docs.tryallapi.com/) |
| **實測模型彙總（中文）** | [https://xianyu110.github.io/tryallapi-hub/](https://xianyu110.github.io/tryallapi-hub/) |
| **API 參考（Apifox）** | [https://5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn) |
| **聯絡** | [提交聯絡表單](https://github.com/xianyu110/tryallapi/issues/new?template=contact.yml) |

> **免責聲明：** TryAllAPI 是**第三方 API 彙整平台**，與 OpenAI、Anthropic、Google 或任何其他模型廠商均無關聯，亦未獲其認可或授權。模型可用性與價格會變動，請一律以即時控制台與[價格頁](https://tryallapi.com/pricing)為準。

---

## 這是什麼

TryAllAPI 是按用量付費的 AI API 彙整平台：

- **一個入口接入多家廠商** —— 依模型名稱切換即可，Base URL 與 API Key 維持不變。
- **300+ 模型** —— 涵蓋多家主流廠商的文字、圖像（含 GPT Image 2.6 Flare / Sunburst）、影片與音樂模型（模型數量會變動，請以模型廣場 / 價格頁為準）。
- **OpenAI 相容** —— 可直接替換官方 OpenAI SDK，以及大多數採用 `/v1` 協定的工具。
- **美元按量計費** —— 低門檻儲值；餘額不會過期（依網站目前條款為準）。
- **海外模型國內直連，免魔法、免翻牆** —— GPT、Claude、Gemini、Grok、Midjourney 等國外模型在國內網路可直接呼叫，無需 VPN / 代理、無需海外信用卡或海外手機號；入口 `https://tryallapi.com/v1`（國內節點 `https://api.tryallapi.com/v1`）。
- **國產模型官方價約 1.5 折** —— Qwen、DeepSeek、豆包、可靈、Kimi、GLM、MiniMax 等：依官網「儲值 1:1 對應美元」口徑（1 元 = 1 美元額度），平台基準價折算約官方人民幣價 15%（約 1.5 折）；支援低倍率分組時可低至約 1 折。便宜、實惠、穩定。

---

## 快速開始

1. [註冊](https://tryallapi.com/register) 並登入。
2. 如有需要，先[儲值](https://tryallapi.com/console/topup)。
3. 在[控制台 → 權杖](https://tryallapi.com/console/token)建立 API Key。
4. 將用戶端指向 `https://tryallapi.com/v1`，並使用模型廣場 / 價格頁中的正確模型 ID。

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",  # 切勿提交真實 Key
    base_url="https://tryallapi.com/v1",
)

completion = client.chat.completions.create(
    model="gpt-4o",  # 或模型廣場中的任意模型 ID
    messages=[{"role": "user", "content": "Hello"}],
)
print(completion.choices[0].message.content)
```

### Node.js

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_API_KEY", // 切勿提交真實 Key
  baseURL: "https://tryallapi.com/v1",
});

const completion = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Hello" }],
});
console.log(completion.choices[0].message.content);
```

### cURL

```bash
curl https://tryallapi.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## 價格

計費通常為 **官方標價 × 分組倍率**，以**美元**結算。即時價格請見：

- **價格 / 模型廣場：** [https://tryallapi.com/pricing](https://tryallapi.com/pricing)
- **逐模型指南：** [https://docs.tryallapi.com](https://docs.tryallapi.com/)

---

## 文件與指南

- 模型呼叫指南與價格說明：[docs.tryallapi.com](https://docs.tryallapi.com/)
- **278 個模型實測彙總（中文，含逐模型文章與實測截圖）：** [xianyu110.github.io/tryallapi-hub](https://xianyu110.github.io/tryallapi-hub/)
- OpenAPI / Apifox：[5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn)
- 新聞 / 更新：[tryallapi.com/news](https://tryallapi.com/news)

---

## 安全性

- **切勿提交 API Key**，也不要貼到公開的 Issue / PR 中。
- 優先使用環境變數（`OPENAI_API_KEY`）或密鑰管理服務。
- 一旦 Key 外洩，請立即輪替。

---

## 相關（可選整合）

特定用戶端的接入教學（如 WorkBuddy）放在**獨立**的儲存庫中。本儲存庫是 TryAllAPI 的**獨立產品 README**，並非 WorkBuddy（或其他產品）的品牌頁。

---

## 授權條款

本儲存庫文件依現狀提供，僅供公開參考。TryAllAPI 服務本身由 [tryallapi.com](https://tryallapi.com/) 營運；使用條款以該網站為準。
