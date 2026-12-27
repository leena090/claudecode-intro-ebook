---
title: "[공] PR Steward — PR을 자동으로 감시하고 수정해주는 에이전트"
description: "PR Steward는 GitHub Pull Request를 자동으로 감시하면서 리뷰 의견이 오면 Claude가 직접 수정·답변해주는 기능이에요. 팀 작업에서 PR 처리 속도를 크게 높여줘요"
tags: ["pr-steward", "pull-request", "PR", "코드리뷰", "github", "자동화", "자동생성"]
category: "advanced"
order: 38
lastUpdated: "2026-11-29"
---

<div class="note-star">
★ <strong>공식 문서 기반</strong> — code.claude.com/docs/en/pr-steward. <code>[공]</code><br />
⚠️ 이 기능의 세부 사항은 공식 문서를 꼭 확인하세요.
</div>

## PR Steward가 뭔가요?

**PR Steward(피알 스튜어드)**는 GitHub Pull Request(PR)를 자동으로 감시하면서, 리뷰어가 의견을 남기면 **Claude가 직접 코드를 수정하거나 답변을 달아주는 에이전트**예요.

> 🔧 **비유**: 내가 제출한 보고서에 선생님이 빨간 펜으로 지적을 써두면, 조교가 대신 그 지적들을 반영해서 보고서를 고쳐주는 것 같아요. 나는 큰 방향만 결정하면 되고, 세세한 수정은 Steward가 처리해 줘요.

---

## 기존 Code Review와 뭐가 달라요?

| | Code Review | PR Steward |
|-|------------|-----------|
| 역할 | PR 올리기 전 버그 발견 | PR 올린 후 리뷰 처리 |
| 시점 | 코딩 → PR 작성 단계 | PR 제출 → 리뷰 단계 |
| 동작 | Claude가 코드 검토 후 의견 제시 | 리뷰어 의견에 Claude가 자동 대응 |

> 🔄 **함께 쓰면 최강**: Code Review로 먼저 버그 잡고 PR 올린 뒤, PR Steward가 리뷰어 의견에 자동 대응!

---

## 주요 기능

### 👁️ 자동 감시
PR에 리뷰 댓글이 달리면 PR Steward가 자동으로 감지해요.

### 🔧 자동 수정
"여기 null 체크 추가해 주세요" 같은 명확한 수정 요청은 Claude가 직접 코드를 고치고 커밋해 줘요.

### 💬 자동 답변
의도·설계 질문에는 Claude가 맥락에 맞는 답변을 달아줄 수 있어요.

### 🔒 보안 필터
외부 리뷰어의 댓글이 악의적인 명령을 포함하더라도, PR Steward는 사전 설정된 범위 내에서만 동작해요.

---

## 어떻게 설정하나요?

```yaml
# .github/workflows/pr-steward.yml (추정 — 공식 문서 확인 필요)
name: PR Steward
on:
  pull_request_review_comment:
    types: [created]
jobs:
  steward:
    uses: anthropics/claude-code-action@v1
    with:
      mode: pr-steward
```

> ⚠️ **주의**: 실제 설정 방법은 공식 문서를 확인하세요. 위 예시는 개념적 설명이에요.

---

## 보안 고려사항

PR Steward는 외부에서 오는 리뷰 댓글을 처리하므로, 보안이 특히 중요해요.

**자동으로 처리되는 것:**
- 명확한 코드 수정 요청 (린트 오류, 간단한 버그)
- 스타일 가이드 위반 수정

**사람이 직접 판단해야 하는 것:**
- 아키텍처 변경 제안
- 의존성 추가
- 보안 관련 변경

---

## 팀에서 쓰면 이런 점이 좋아요

```
팀원 A: PR 올림
리뷰어 B: "함수명 camelCase로 바꿔주세요"
PR Steward: (자동으로) 함수명 변경 커밋
팀원 A: 알림 받고 확인 → 승인

전통 방식보다 사람이 개입하는 단계가 줄어들어요!
```

---

## 관련 공식 문서

| 문서 | 내용 |
|------|------|
| [PR Steward 개요](https://code.claude.com/docs/en/pr-steward) | 기능 소개 |
| [설정하기](https://code.claude.com/docs/en/pr-steward-setup) | 초기 설정 방법 |
| [PR 처리 방식](https://code.claude.com/docs/en/pr-steward-pull-requests) | PR 처리 상세 |
| [보안 가이드](https://code.claude.com/docs/en/pr-steward-security) | 보안 설정 |
| [트러블슈팅](https://code.claude.com/docs/en/pr-steward-troubleshooting) | 문제 해결 |

---

## 관련 링크

- [공식] [PR Steward 문서](https://code.claude.com/docs/en/pr-steward)
- 함께 보기: [Code Review 기능](https://code.claude.com/docs/en/code-review)
