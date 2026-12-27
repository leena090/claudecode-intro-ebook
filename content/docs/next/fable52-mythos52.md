---
title: "[블] Fable 5.2 & Mythos 5.2 출시: 코딩·금융·과학 최강 모델 등장"
description: "2026년 11월, Anthropic의 최상위 모델 Fable 5.2와 Mythos 5.2가 출시됐어요. 기술적인 고난도 작업에서 새로운 기준을 세웠습니다"
tags: ["모델", "fable-5-2", "mythos-5-2", "5.2", "최상위모델", "자동생성"]
category: "next"
order: 25
lastUpdated: "2026-11-29"
---

<div class="note-star">
★ <strong>공식 블로그 발표 기준</strong> — Fable 5.2 & Mythos 5.2 (2026-11-09). <code>[블]</code>
</div>

## Fable 5.2와 Mythos 5.2가 뭔가요?

2026년 11월 9일, Anthropic이 최상위 모델 라인업을 업데이트했어요. **Fable 5.2**와 **Mythos 5.2**는 "코딩·금융·과학에서 새로운 기준을 세운 가장 강력한 모델들"이에요.

> 🏆 **비유**: 슈퍼카 라인업에서도 최상위 에디션이 나온 것처럼. 대부분의 사람은 Sonnet이나 Opus로 충분하지만, 가장 까다로운 작업에는 이 모델들이 필요해요.

---

## 두 모델의 차이

| 모델 | 특성 | 주요 용도 |
|------|------|-----------|
| **Fable 5.2** | 최고 성능 범용 | 고도의 코딩, 복잡한 추론 |
| **Mythos 5.2** | 금융·과학 특화 | 금융 분석, 과학 연구 보조 |

> ⚠️ **주의 (추정)**: Fable 5.2는 Claude Code에서 모델 선택 시 사용할 수 있지만, Mythos 5.2는 특수 목적이라 일반 Claude Code 사용자보다는 연구자·전문가용에 가까울 수 있어요. 공식 문서 확인을 권장드려요.

---

## Fable 5와 비교하면?

Fable 5는 2026년 6월에 출시된 이후 미국 수출 통제로 한때 접근이 제한됐다가 7월에 글로벌 복귀했어요. 이번 5.2 버전은 그 이후 첫 번째 주요 업데이트예요.

> 📊 **추정 기준**: Anthropic이 ".2"를 붙인 것은 단순 버그 수정이 아니라 성능 면에서 의미 있는 개선이 있을 때예요.

---

## 언제 Fable 5.2를 써야 하나요?

| 상황 | 추천 여부 |
|------|-----------|
| 평소 코딩 작업 | ❌ Sonnet 5.5로 충분해요 |
| 복잡한 아키텍처 설계 | ✅ 고려해볼 만해요 |
| 대형 프로젝트 자동화 | ✅ Opus 5.5나 Fable 5.2 적합 |
| 금융·과학 분석 작업 | ✅✅ Mythos 5.2 추천 |

> 💰 **비용 주의**: 최상위 모델은 그만큼 비용도 높아요. 대부분의 작업은 Sonnet 5.5나 Opus 5.5로 충분해요. Fable/Mythos는 "도저히 다른 모델로 안 풀릴 때" 쓰는 것이 좋아요.

---

## Anthropic IPO와 함께 발표된 이유

Fable 5.2는 흥미롭게도 Anthropic이 미국 SEC에 IPO(기업공개) S-1 신청서를 제출한 직후인 2026년 11월 9일에 발표됐어요.

> 📰 **참고**: Anthropic은 2026년 11월에 주당 $83에 IPO를 완료했어요. Claude Code 입문과는 직접 관련이 없지만, 이 시기에 최고 모델을 선보인 건 의미 있는 타이밍이에요.

---

## Claude Code에서 모델 바꾸는 법

```bash
# settings.json에서 기본 모델 변경
# ~/.claude/settings.json
{
  "model": "claude-fable-5-2"
}
```

또는 대화 중 `/model` 명령어로 선택할 수 있어요.

---

## 관련 링크

- [공식] [Fable 5.2 & Mythos 5.2 발표 블로그](https://www.anthropic.com/news/claude-fable-5-2-mythos-5-2) (2026-11-09)
- [공식] [모델 설정 문서](https://code.claude.com/docs/en/model-config)
- 이전 모델 정리: [Opus 5.5·Sonnet 5.5·Haiku 5.5](./new-models-5-5.md)
