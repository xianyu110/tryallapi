# TryAllAPI

[English](./README.md) | **简体中文** | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md)

**OpenAI 兼容的多模型 API 网关** —— 一个 Base URL，300+ 模型（GPT、Claude、Gemini、DeepSeek、Grok、Qwen、Kimi、GPT Image 2.6 等）。

_更新于：2026-12-24（Asia/Shanghai）。_

| | |
|---|---|
| **官网** | [https://tryallapi.com](https://tryallapi.com/) |
| **OpenAI 兼容 Base URL** | `https://tryallapi.com/v1` |
| **Chat Completions** | `https://tryallapi.com/v1/chat/completions` |
| **价格页** | [https://tryallapi.com/pricing](https://tryallapi.com/pricing) |
| **文档** | [https://docs.tryallapi.com](https://docs.tryallapi.com/) |
| **实测模型汇总（中文）** | [https://xianyu110.github.io/tryallapi-hub/](https://xianyu110.github.io/tryallapi-hub/) |
| **API 参考（Apifox）** | [https://5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn) |
| **联系** | [提交联系表单](https://github.com/xianyu110/tryallapi/issues/new?template=contact.yml) |

> **免责声明：** TryAllAPI 是**第三方 API 聚合平台**，与 OpenAI、Anthropic、Google 或任何其他模型厂商均无关联，也未获其认可或授权。模型可用性与价格会变动，请始终以实时控制台与[价格页](https://tryallapi.com/pricing)为准。

---

## 这是什么

TryAllAPI 是按量付费的 AI API 聚合平台：

- **一个入口接入多家厂商** —— 按模型名称切换即可，Base URL 与 API Key 保持不变。
- **300+ 模型** —— 覆盖多家主流厂商的文本、图像（含 GPT Image 2.6 Flare / Sunburst）、视频与音乐模型（模型数量会变动，请以模型广场 / 价格页为准）。
- **OpenAI 兼容** —— 可直接替换官方 OpenAI SDK，以及大多数使用 `/v1` 协议的工具。
- **美元按量计费** —— 低门槛充值；余额不过期（以站点当前条款为准）。
- **海外模型国内直连，免魔法、免翻墙** —— GPT、Claude、Gemini、Grok、Midjourney 等国外模型在国内网络可直接调用，无需 VPN / 代理、无需海外信用卡或海外手机号；入口 `https://tryallapi.com/v1`（国内节点 `https://api.tryallapi.com/v1`）。
- **国产模型官方价约 1.5 折** —— Qwen、DeepSeek、豆包、可灵、Kimi、GLM、MiniMax 等：按官网「充值 1:1 对应美元」口径（1 元 = 1 美元额度），平台基准价折算约官方人民币价 15%（约 1.5 折）；支持低倍率分组时可低至约 1 折。便宜、实惠、稳定。

---

## 快速开始

1. [注册](https://tryallapi.com/register) 并登录。
2. 如有需要，先[充值](https://tryallapi.com/console/topup)。
3. 在[控制台 → 令牌](https://tryallapi.com/console/token)创建 API Key。
4. 将客户端指向 `https://tryallapi.com/v1`，并使用模型广场 / 价格页中的准确模型 ID。

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",  # 切勿提交真实 Key
    base_url="https://tryallapi.com/v1",
)

completion = client.chat.completions.create(
    model="gpt-4o",  # 或模型广场中的任意模型 ID
    messages=[{"role": "user", "content": "Hello"}],
)
print(completion.choices[0].message.content)
```

### Node.js

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_API_KEY", // 切勿提交真实 Key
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

## 价格

计费通常为 **官方标价 × 分组倍率**，以**美元**结算。实时价格见：

- **价格 / 模型广场：** [https://tryallapi.com/pricing](https://tryallapi.com/pricing)
- **逐模型指南：** [https://docs.tryallapi.com](https://docs.tryallapi.com/)

---

## 文档与指南

- 模型调用指南与价格说明：[docs.tryallapi.com](https://docs.tryallapi.com/)
- **278 个模型实测汇总（中文，含逐模型文章与实操截图）：** [xianyu110.github.io/tryallapi-hub](https://xianyu110.github.io/tryallapi-hub/)
- OpenAPI / Apifox：[5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn)
- 新闻 / 更新：[tryallapi.com/news](https://tryallapi.com/news)

---

## 安全

- **切勿提交 API Key**，也不要粘贴到公开的 Issue / PR 中。
- 优先使用环境变量（`OPENAI_API_KEY`）或密钥管理服务。
- 一旦 Key 泄露，请立即轮换。

---

## 相关（可选集成）

特定客户端的接入教程（如 WorkBuddy）放在**单独**的仓库中。本仓库是 TryAllAPI 的**独立产品 README**，并非 WorkBuddy（或其他产品）的品牌页。

---

## 许可证

本仓库文档按现状提供，供公开参考。TryAllAPI 服务本身由 [tryallapi.com](https://tryallapi.com/) 运营；使用条款以该网站为准。
