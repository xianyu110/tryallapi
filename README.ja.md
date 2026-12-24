# TryAllAPI

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | **日本語** | [한국어](./README.ko.md)

**OpenAI 互換のマルチモデル API ゲートウェイ** — 1 つのベース URL で 300 以上のモデル（GPT、Claude、Gemini、DeepSeek、Grok、Qwen、Kimi、GPT Image 2.6 など）を利用できます。

_更新: 2026-12-24（Asia/Shanghai）。_

| | |
|---|---|
| **ウェブサイト** | [https://tryallapi.com](https://tryallapi.com/) |
| **OpenAI 互換ベース URL** | `https://tryallapi.com/v1` |
| **Chat Completions** | `https://tryallapi.com/v1/chat/completions` |
| **料金ページ** | [https://tryallapi.com/pricing](https://tryallapi.com/pricing) |
| **ドキュメント** | [https://docs.tryallapi.com](https://docs.tryallapi.com/) |
| **検証済みモデルハブ（中国語）** | [https://xianyu110.github.io/tryallapi-hub/](https://xianyu110.github.io/tryallapi-hub/) |
| **API リファレンス（Apifox）** | [https://5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn) |
| **お問い合わせ** | [お問い合わせフォーム](https://github.com/xianyu110/tryallapi/issues/new?template=contact.yml) |

> **免責事項：** TryAllAPI は**第三者の API アグリゲーター**です。OpenAI、Anthropic、Google、その他のモデルベンダーとは提携しておらず、承認や公式提供も受けていません。モデルの可用性と価格は変更されるため、常にライブのコンソールおよび[料金ページ](https://tryallapi.com/pricing)をご確認ください。

---

## TryAllAPI とは

TryAllAPI は従量課金制の AI API アグリゲーションプラットフォームです：

- **1 つのエンドポイントで複数プロバイダー** — モデル名を切り替えるだけで、ベース URL と API キーはそのまま利用できます。
- **300 以上のモデル** — 主要ベンダーのテキスト、画像（GPT Image 2.6 Flare / Sunburst を含む）、動画、音楽モデルをカバー（モデル数は変動するため、モデルプラザ / 料金ページでご確認ください）。
- **OpenAI 互換** — 公式の OpenAI SDK や `/v1` に対応するほとんどのツールにそのまま組み込めます。
- **米ドル建て従量課金** — 少額からチャージ可能。残高は失効しません（最新条件はサイトをご確認ください）。
- **海外モデルは中国本土から直接利用可能（VPN・ブロック回避不要）** — GPT、Claude、Gemini、Grok、Midjourney などの海外モデルを、VPN / プロキシ、海外クレジットカード、海外電話番号なしで中国国内のネットワークからそのまま呼び出せます。入口は `https://tryallapi.com/v1`（国内ノード `https://api.tryallapi.com/v1`）。
- **中国国産モデルは公式価格の約 1.5 割** — Qwen、DeepSeek、Doubao、Kling、Kimi、GLM、MiniMax など。サイトの「チャージ 1:1 で米ドル残高」（1 元 = 1 米ドル）に基づき、プラットフォーム基準価格は公式人民元価格の約 15%（約 1.5 割）相当。低倍率グループ適用時は約 1 割まで下がります。安価でお得、安定しています。

---

## クイックスタート

1. [登録](https://tryallapi.com/register) してログインします。
2. 必要に応じて[チャージ](https://tryallapi.com/console/topup)します。
3. [コンソール → トークン](https://tryallapi.com/console/token)で API キーを作成します。
4. クライアントを `https://tryallapi.com/v1` に向け、モデルプラザ / 料金ページに記載の正確なモデル ID を使用します。

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",  # 実際のキーをコミットしないでください
    base_url="https://tryallapi.com/v1",
)

completion = client.chat.completions.create(
    model="gpt-4o",  # またはモデルプラザの任意のモデル ID
    messages=[{"role": "user", "content": "Hello"}],
)
print(completion.choices[0].message.content)
```

### Node.js

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_API_KEY", // 実際のキーをコミットしないでください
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

## 料金

課金は通常 **公式定価 × グループ倍率** で、**米ドル**建てです。最新の一覧はこちら：

- **料金 / モデルプラザ：** [https://tryallapi.com/pricing](https://tryallapi.com/pricing)
- **モデル別ガイド：** [https://docs.tryallapi.com](https://docs.tryallapi.com/)

---

## ドキュメントとガイド

- モデル呼び出しガイドと料金の注記：[docs.tryallapi.com](https://docs.tryallapi.com/)
- **278 モデル検証済みハブ（中国語、モデル別記事＋実際のスクリーンショット付き）：** [xianyu110.github.io/tryallapi-hub](https://xianyu110.github.io/tryallapi-hub/)
- OpenAPI / Apifox：[5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn)
- ニュース / 更新情報：[tryallapi.com/news](https://tryallapi.com/news)

---

## セキュリティ

- **API キーをコミットしないでください。** 公開 Issue / PR に貼り付けるのも避けてください。
- 環境変数（`OPENAI_API_KEY`）やシークレットストアの利用を推奨します。
- キーが漏洩した場合は直ちにローテーションしてください。

---

## 関連（オプションの統合）

クライアント固有の使い方（例：WorkBuddy）は**別**のリポジトリにあります。このリポジトリは TryAllAPI の**独立した製品 README** であり、WorkBuddy（または他の製品）のブランドページではありません。

---

## ライセンス

このリポジトリのドキュメントは現状のまま公開参考として提供されます。TryAllAPI サービス自体は [tryallapi.com](https://tryallapi.com/) により運営されており、利用規約は同サイトのものが適用されます。
