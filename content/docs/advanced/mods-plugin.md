---
title: "[공] Mods — 몇 줄의 TypeScript로 Claude Code의 외모와 행동 바꾸기"
description: "Mods는 TypeScript 코드 몇 줄로 Claude Code의 인터페이스와 동작 방식을 직접 커스터마이징하는 기능이에요. CLI와 데스크톱 앱 모두 지원해요"
tags: ["mods", "모드", "플러그인", "커스터마이징", "typescript", "자동생성"]
category: "advanced"
order: 37
lastUpdated: "2026-11-29"
---

<div class="note-star">
★ <strong>공식 마케팅 발표 기준</strong> (2026-10-01). CLI와 데스크톱 앱 모두 지원. <code>[공]</code>
</div>

## Mods가 뭔가요?

**Mods(모드)**는 **TypeScript 코드 몇 줄로 Claude Code의 모습과 행동 방식을 바꿀 수 있는 기능**이에요.

> 🎨 **비유**: 스마트폰 테마를 설치하면 화면 색깔이 바뀌고, 기능 앱을 추가하면 새 버튼이 생기는 것처럼. Mods는 Claude Code를 "내 스타일"로 꾸미고 나만의 기능을 추가하는 도구예요.

---

## Mods로 뭘 바꿀 수 있나요?

### 🎨 인터페이스 변경
- 색상 테마 (다크/라이트/커스텀 컬러)
- 폰트, 아이콘, 레이아웃
- 상태 표시줄(statusline) 커스터마이징

### ⚙️ 행동 방식 변경
- 특정 명령어에 자동 반응하는 훅(hooks) 추가
- 도구 호출 전후 커스텀 로직 실행
- 출력 형식 변경

### 🔧 새 기능 추가
- 사이드 패널 (파일 목록, 메모, 대시보드 등)
- 슬래시 명령어 추가
- 외부 서비스 연동

---

## 간단한 예시

```typescript
// 내 첫 번째 Mod: 응답 완료 시 알림음 재생
export default {
  name: "beep-on-done",
  hooks: {
    afterToolCall: (tool) => {
      if (tool.name === "complete") {
        playSound("beep.mp3");
      }
    }
  }
};
```

> 💡 TypeScript를 모른다면 걱정 마세요. Claude Code에게 "이런 Mod를 만들어줘"라고 부탁하면 대신 작성해 줘요!

---

## Mods vs 플러그인(Plugins)

| | Mods | 플러그인 |
|-|------|---------|
| 목적 | 인터페이스·행동 커스터마이징 | 새 도구·기능 추가 |
| 복잡도 | 간단 (몇 줄~몇십 줄) | 더 복잡한 구조 |
| 배포 | 로컬 사용 or 공유 | 마켓플레이스 등록 가능 |
| 언어 | TypeScript | TypeScript/JavaScript |

> 🛒 Mods는 Plugin Marketplace에서 다른 사람이 만든 것을 받아서 쓸 수도 있어요.

---

## 어디서 쓸 수 있나요?

- ✅ **CLI (터미널)**: 지원
- ✅ **Claude Code Desktop**: 지원 (macOS, Windows, Linux 베타)

---

## 관련 공식 문서

Mods는 꽤 풍부한 하위 문서 체계를 갖추고 있어요:

| 문서 | 내용 |
|------|------|
| [개요](https://code.claude.com/docs/en/plugins/mods/overview) | Mods 소개 |
| [만들기](https://code.claude.com/docs/en/plugins/mods/create) | 첫 Mod 만드는 방법 |
| [레퍼런스](https://code.claude.com/docs/en/plugins/mods/reference) | 전체 API 목록 |
| [인터페이스](https://code.claude.com/docs/en/plugins/mods/interface) | UI 커스터마이징 |
| [갤러리](https://code.claude.com/docs/en/plugins/mods/gallery) | 예제 모음 |
| [이벤트](https://code.claude.com/docs/en/plugins/mods/events) | 사용 가능한 이벤트 목록 |
| [API](https://code.claude.com/docs/en/plugins/mods/api) | Mod API 레퍼런스 |

---

## 입문자를 위한 첫 걸음

지금 당장 Mod를 직접 만들기 어렵다면:

1. **Plugin Marketplace에서 Mod 검색** → 마음에 드는 것 설치
2. **Claude Code에게 부탁** → "다크 테마 Mod 만들어줘"
3. **공식 갤러리 확인** → 예제 보면서 익히기

---

## 관련 링크

- [공식] [Mods 개요 문서](https://code.claude.com/docs/en/plugins/mods/overview)
- [공식] [마케팅 페이지 발표](https://claude.com/claude-code) (2026-10-01)
- 함께 보기: [플러그인 소개](./plugins.md), [Plugin Marketplace](./plugin-marketplace.md)
