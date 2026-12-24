# TryAllAPI

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | **한국어**

**OpenAI 호환 멀티 모델 API 게이트웨이** — 하나의 Base URL로 300개 이상의 모델(GPT, Claude, Gemini, DeepSeek, Grok, Qwen, Kimi, GPT Image 2.6 등)을 사용할 수 있습니다.

_갱신: 2026-12-24 (Asia/Shanghai)._

| | |
|---|---|
| **웹사이트** | [https://tryallapi.com](https://tryallapi.com/) |
| **OpenAI 호환 Base URL** | `https://tryallapi.com/v1` |
| **Chat Completions** | `https://tryallapi.com/v1/chat/completions` |
| **요금 페이지** | [https://tryallapi.com/pricing](https://tryallapi.com/pricing) |
| **문서** | [https://docs.tryallapi.com](https://docs.tryallapi.com/) |
| **검증된 모델 허브(중국어)** | [https://xianyu110.github.io/tryallapi-hub/](https://xianyu110.github.io/tryallapi-hub/) |
| **API 레퍼런스(Apifox)** | [https://5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn) |
| **문의** | [문의 양식 제출](https://github.com/xianyu110/tryallapi/issues/new?template=contact.yml) |

> **면책 조항:** TryAllAPI는 **제3자 API 집계 플랫폼**입니다. OpenAI, Anthropic, Google 또는 기타 모델 제공업체와 제휴 관계가 없으며, 공식 승인을 받은 제품도 아닙니다. 모델의 가용성과 가격은 변경될 수 있으므로 항상 실시간 콘솔과 [요금 페이지](https://tryallapi.com/pricing)를 기준으로 확인하세요.

---

## TryAllAPI란?

TryAllAPI는 종량제 AI API 집계 플랫폼입니다:

- **하나의 엔드포인트로 여러 제공업체** — 모델 이름만 바꾸면 되고, Base URL과 API Key는 그대로 유지합니다.
- **300개 이상의 모델** — 주요 업체의 텍스트, 이미지(GPT Image 2.6 Flare / Sunburst 포함), 비디오, 음악 모델을 제공합니다(카탈로그는 변동될 수 있으므로 모델 광장 / 요금 페이지에서 확인하세요).
- **OpenAI 호환** — 공식 OpenAI SDK와 `/v1`을 사용하는 대부분의 도구에 그대로 적용할 수 있습니다.
- **USD 종량제** — 소액부터 충전할 수 있으며 잔액은 만료되지 않습니다(최신 조건은 사이트를 확인하세요).
- **해외 모델, 중국 본토에서 바로 사용(VPN·방화벽 우회 불필요)** — GPT, Claude, Gemini, Grok, Midjourney 등 해외 모델을 VPN / 프록시, 해외 신용카드, 해외 휴대폰 번호 없이 중국 내 네트워크에서 바로 호출할 수 있습니다. Base URL은 `https://tryallapi.com/v1`(국내 노드 `https://api.tryallapi.com/v1`).
- **중국 국산 모델, 공식 가격의 약 1.5할** — Qwen, DeepSeek, Doubao, Kling, Kimi, GLM, MiniMax 등. 사이트의 "충전 1:1 달러 크레딧"(1위안 = 1달러) 기준으로 플랫폼 기본가는 공식 위안 가격의 약 15%(약 1.5할) 수준이며, 저배율 그룹 적용 시 약 1할까지 낮아집니다. 저렴하고 실속 있으며 안정적입니다.

---

## 빠른 시작

1. [회원가입](https://tryallapi.com/register) 후 로그인합니다.
2. 필요하다면 [충전](https://tryallapi.com/console/topup)하세요.
3. [콘솔 → 토큰](https://tryallapi.com/console/token)에서 API Key를 생성합니다.
4. 클라이언트를 `https://tryallapi.com/v1`로 지정하고, 모델 광장 / 요금 페이지에 있는 정확한 모델 ID를 사용합니다.

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",  # 실제 Key를 커밋하지 마세요
    base_url="https://tryallapi.com/v1",
)

completion = client.chat.completions.create(
    model="gpt-4o",  # 또는 모델 광장의 임의 모델 ID
    messages=[{"role": "user", "content": "Hello"}],
)
print(completion.choices[0].message.content)
```

### Node.js

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_API_KEY", // 실제 Key를 커밋하지 마세요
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

## 요금

과금은 일반적으로 **공식 정가 × 그룹 배율**이며 **USD**로 청구됩니다. 실시간 목록은 아래에서 확인하세요:

- **요금 / 모델 광장:** [https://tryallapi.com/pricing](https://tryallapi.com/pricing)
- **모델별 가이드:** [https://docs.tryallapi.com](https://docs.tryallapi.com/)

---

## 문서 및 가이드

- 모델 호출 가이드와 가격 메모: [docs.tryallapi.com](https://docs.tryallapi.com/)
- **278개 모델 검증 허브(중국어, 모델별 글 + 실제 스크린샷):** [xianyu110.github.io/tryallapi-hub](https://xianyu110.github.io/tryallapi-hub/)
- OpenAPI / Apifox: [5oq7d57fbk.apifox.cn](https://5oq7d57fbk.apifox.cn)
- 뉴스 / 업데이트: [tryallapi.com/news](https://tryallapi.com/news)

---

## 보안

- **API Key를 커밋하지 마세요.** 공개 Issue / PR에 붙여넣는 것도 피해야 합니다.
- 환경 변수(`OPENAI_API_KEY`) 또는 시크릿 저장소를 사용하는 것이 좋습니다.
- Key가 유출된 경우 즉시 교체(로테이션)하세요.

---

## 관련(선택적 통합)

클라이언트별 사용법(예: WorkBuddy)은 **별도** 저장소에 있습니다. 이 저장소는 TryAllAPI의 **독립된 제품 README**이며 WorkBuddy(또는 다른 제품)의 브랜드 페이지가 아닙니다.

---

## 라이선스

이 저장소의 문서는 공개 참고용으로 있는 그대로 제공됩니다. TryAllAPI 서비스 자체는 [tryallapi.com](https://tryallapi.com/)에서 운영되며, 이용 약관은 해당 웹사이트의 약관을 따릅니다.
