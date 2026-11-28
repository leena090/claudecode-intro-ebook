---
title: "[공] Mods — TypeScript 몇 줄로 Claude Code 외관·동작 바꾸기"
description: "Claude Code의 UI 테마, 패널, 버튼, 상태줄 등을 TypeScript 코드로 커스터마이징하는 Mods 기능. CLI와 데스크톱 앱 모두 지원 (2026년 10월 출시)"
tags: ["자동생성", "Mods", "모드", "커스터마이징", "TypeScript", "플러그인", "고급"]
category: "advanced"
order: 27
lastUpdated: "2026-11-28"
---

<div class="note-star">
★ <strong>[공]</strong> 공식 문서: <a href="https://code.claude.com/docs/en/plugins/mods/overview">code.claude.com/docs/en/plugins/mods/overview</a><br />
★ 출시일: 2026년 10월 1일 (Blog: "Mods: Change how Claude Code behaves and looks with a few lines of TypeScript")<br />
★ CLI + 데스크톱 앱 모두 지원. 추정 내용은 "추정" 명시.
</div>

## Mods가 뭔가요?

**Mods(모드)** 는 Claude Code의 **겉모습과 동작 방식을 TypeScript 코드로 바꿀 수 있는 기능**이에요.

> 🍱 **비유**: 스마트폰 케이스와 위젯 같은 거예요. 폰 자체를 분해하지 않아도, 케이스를 갈고 화면 위젯을 바꾸면 완전히 다른 느낌이 되잖아요. Mods는 Claude Code에 그런 "케이스와 위젯"을 달아주는 기능이에요.

구체적으로 바꿀 수 있는 것들:
- 🎨 **테마(색상·폰트)** — 다크 모드, 커스텀 컬러 팔레트
- 📊 **상태줄(Status line)** — 하단 상태 바에 토큰 수·시간·브랜치 표시
- 🗂️ **패널(Panel)** — 대화 옆에 항상 보이는 추가 정보 창
- 🔔 **토스트(Toast)** — 작업 완료 시 팝업 알림
- ⌨️ **슬래시 명령어** — `/my-command` 같은 나만의 명령어 추가

---

## 어디에서 쓸 수 있나요?

| 환경 | 지원 여부 |
|---|---|
| CLI (터미널) | ✅ 지원 |
| 데스크톱 앱 | ✅ 지원 |
| 웹 (claude.ai/code) | 추정 — 미확인 |
| VS Code 확장 | 추정 — 부분 지원 가능 |

---

## 간단한 Mod 예시

### 예시 1: 상태줄에 현재 모델 표시

```typescript
// ~/.claude/mods/show-model.ts
export default {
  name: "show-model",
  statusline: (ctx) => `🤖 ${ctx.model}`,
};
```

이 코드를 저장하면 Claude Code 하단에 현재 사용 중인 모델 이름이 표시돼요.

> 🍱 **비유**: 자동차 대시보드에 현재 기어를 보여주는 작은 표시등을 달아주는 것과 같아요.

### 예시 2: 나만의 슬래시 명령어

```typescript
// ~/.claude/mods/my-commands.ts
export default {
  name: "my-commands",
  commands: [
    {
      name: "review-kor",
      description: "한국어로 코드 리뷰해줘",
      prompt: "이 코드를 한국어로 상세히 리뷰해줘. 개선점과 잘된 점 모두 알려줘.",
    },
  ],
};
```

이제 `/review-kor`만 입력하면 한국어 코드 리뷰를 바로 시작할 수 있어요!

---

## Mod 설치 방법

### 방법 1: Plugin Marketplace에서 설치

1. Claude Code에서 `/plugins` 명령어 실행
2. "Mods" 카테고리 탐색
3. 원하는 Mod 선택 후 설치

### 방법 2: 직접 만들기

```bash
# Mods 디렉터리 생성
mkdir -p ~/.claude/mods

# TypeScript 파일 생성
touch ~/.claude/mods/my-mod.ts

# Claude Code 재시작 (또는 /reload)
```

<div class="note-star">
⚠️ <strong>TypeScript 몰라도 괜찮아요!</strong> Anthropic이 제공하는 갤러리에서 완성된 Mods를 복사해서 쓸 수 있어요. 직접 TypeScript를 쓸 필요 없이, Claude한테 "이런 Mod 만들어줘"라고 하면 코드를 대신 짜줘요. 😊
</div>

---

## 어떤 Mods가 인기 있어요? (추정)

공식 Mods 갤러리 (`code.claude.com/docs/en/plugins/mods/gallery`)에서 다양한 예제를 볼 수 있어요. 아래는 추정되는 인기 카테고리예요:

| 카테고리 | 예시 |
|---|---|
| 🎨 **테마** | 다크 모드 강화, 고대비 테마 |
| 📊 **정보 표시** | 토큰 사용량, 비용, 소요 시간 |
| ⌨️ **단축 명령어** | 자주 쓰는 프롬프트 명령어화 |
| 🔔 **알림** | 긴 작업 완료 시 소리·팝업 알림 |
| 🌐 **언어 보조** | 한국어 프롬프트 템플릿 |

---

## Plugin vs Mod — 뭐가 달라요?

| 항목 | Plugin | Mod |
|---|---|---|
| 복잡도 | 높음 (MCP 서버 등) | 낮음 (TypeScript 파일 하나) |
| 기능 범위 | 외부 도구 연동, 완전한 기능 추가 | UI·동작 커스터마이징 |
| 적합 대상 | 개발자 | 일반 사용자도 가능 |
| 설치 위치 | Plugin Marketplace | Mods 갤러리 또는 직접 작성 |

> 🍱 **비유**: Plugin은 "차에 내비게이션을 새로 달기", Mod는 "대시보드 스티커와 방향제 달기" 정도의 차이예요. Mod가 훨씬 가볍고 쉬워요.

---

## 한국어 ebook 독자를 위한 한마디

Mods는 "코딩 초보도 Claude Code를 내 것으로 만들 수 있는 기능"이에요. 복잡한 설정 없이 TypeScript 파일 하나만 만들면 돼요.

**가장 쉬운 시작법**: Claude한테 "내 Claude Code 하단에 현재 사용 중인 모델 이름 보여주는 Mod 만들어줘"라고 하면, 코드를 직접 짜줘요. 그걸 `~/.claude/mods/` 폴더에 저장하면 끝! 🎉
