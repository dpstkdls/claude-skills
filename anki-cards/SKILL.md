---
name: anki-cards
description: Turn things learned in the current session (or user-given text) into Anki cloze cards and push them via AnkiConnect (localhost:8765). Use when the user says "카드화", "카드 만들어", "anki에 넣어줘", "오늘 배운 것 정리해서 anki", "make anki cards", or similar.
---

# Anki 카드 생성 (AnkiConnect)

세션에서 배운 것을 cloze 카드로 만들어 로컬 Anki에 push한다.

## 전제

- Anki 데스크톱 실행 중 + AnkiConnect 애드온(2055492159) 설치되어 있어야 함.
- 먼저 연결 확인: `curl -s localhost:8765 -X POST -d '{"action":"version","version":6}'`
  - 실패하면 "Anki를 실행해 주세요"라고 안내하고 중단.

## 절차

1. **학습 포인트 추출** — 현재 세션(또는 사용자가 준 텍스트)에서 카드 가치가 있는 것만 고른다:
   - 삽질 끝에 알아낸 원인/해결법
   - 처음 알게 된 명령어, 플래그, API 시그니처
   - 헷갈렸던 개념의 명확한 구분
   - 제외: 일반 상식, 이해 못 하고 넘어간 것, 프로젝트 일회성 세부사항
2. **Cloze 카드 초안 작성** — 규칙:
   - 카드 1장 = 사실 1개
   - `{{c1::답}}` 형식, 한 카드에 cloze 1~2개까지만
   - 본문은 한국어, 기술 용어/코드는 영어 그대로
   - Back Extra에 한 줄 맥락(왜 배웠는지, 출처)
   - 태그: `claude` + 분야 태그 (예: `git`, `network`, `js`)
3. **사용자 확인** — 초안 목록을 보여주고 추가/삭제/수정 받은 뒤 push.
4. **Push** — 아래 API 사용.

## AnkiConnect API (POST localhost:8765, JSON)

덱 생성(이미 있으면 no-op):
```json
{"action":"createDeck","version":6,"params":{"deck":"Dev"}}
```

Cloze 모델명 확인 (설치 언어 따라 "Cloze" 또는 "빈칸 채우기"):
```json
{"action":"modelNames","version":6}
```
결과에서 cloze 계열 모델명을 찾아 사용. 필드명도 로케일 따라 다를 수 있으니 `modelFieldNames`로 확인 (보통 `Text`/`Back Extra`).

노트 추가:
```json
{"action":"addNotes","version":6,"params":{"notes":[
  {"deckName":"Dev","modelName":"<cloze 모델명>",
   "fields":{"Text":"git rebase 중단은 {{c1::git rebase --abort}}","Back Extra":"2026-07 rebase 삽질"},
   "tags":["claude","git"]}
]}}
```
- 응답 result 배열에서 `null`은 실패(주로 중복). 실패 건은 사용자에게 알림.

## 기본값

- 덱: `Dev` (사용자가 다른 덱 지정하면 그것 사용)
- 세션에 카드화할 게 3개 미만이면 억지로 만들지 말고 그렇다고 말할 것.
