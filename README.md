# review-myblog-converter

> 1차 노트(옵시디언·Logseq·Notion·Bear·일반 마크다운 등)를 *내* 블로그 톤(네이버 블로그·티스토리·벨로그)으로 변환하는 AI agent skill.
> 한국어 블로그 전용 — *사용자 본인*의 톤을 학습해 같은 데이터에서 결만 바꿔 재작성한다.

[![Made with](https://img.shields.io/badge/Made%20with-Claude%20Skills-blueviolet)](https://docs.claude.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Korean only](https://img.shields.io/badge/Language-Korean%20only-red)](#트리거하지-않는-경우)
[![Companion](https://img.shields.io/badge/Companion-polymedia--review--skill-blueviolet)](https://github.com/rhino-ty/polymedia-review-skill)

---

## 무엇을 하는 스킬인가

옵시디언에 깊이 정리한 리뷰 노트는 그 자체로 좋지만, 블로그에 그대로 올리면 너무 무겁고 길다. 이 스킬은 옵시디언의 *결정체*만 추출해서 **블로그 톤으로 가볍게 재작성**한다.

핵심은 "같은 데이터, 다른 톤":

| 옵시디언 (1차) | 블로그 (2차) |
|---------|-------|
| 무거움, 자기대화 | 가벼움, 독자 호출 |
| 길고 진중 | 짧고 펀치 |
| 4차원 평점 인라인 | 추천/비추천 |
| 분석 + 감정 다 풀음 | *가장 박힌* 1~3개만 |
| 한 글에 모든 차원 | 글 분량 = 노트의 1/3~2/5 |

## 짝꿍 스킬

이 스킬은 **[`polymedia-review-skill`](https://github.com/rhino-ty/polymedia-review-skill)** 과 짝을 이룬다.

```
polymedia-review-skill          # 인터뷰 → 옵시디언 노트
   ↓ (생성된 노트)
review-myblog-converter         # 노트 → 블로그 글
   ↓
네이버 블로그 / 티스토리 / 벨로그
```

단, 이 스킬은 *어떤 형태의 노트나 텍스트*도 인풋으로 받을 수 있다. polymedia-review-skill 종속이 아님.

## 핵심 기능

- **5단계 변환 워크플로우** — 인풋 확인 → 후킹 제목 3안 → 결정체 추출 → 톤 재작성 → 이미지 자리/추신
- **사용자 블로그 톤 가이드** — 정중체+반말 섞기, 강도 있는 감탄+근거, 자조·깐족 결합
- **AI 티 제거 규칙** — em dash, 평면 형용사, 클리셰 도입 차단
- **플랫폼별 미세 조정** — 네이버/티스토리/벨로그 각각의 결에 맞춤
- **자가 점검 체크리스트** — 발행 전 8가지 확인 항목

## 디렉토리 구조

```
review-myblog-converter/
├── SKILL.md                    # 5단계 워크플로우 + 트리거
├── ref/
│   └── myblog-tone.md          # 사용자 블로그 톤 가이드 (살릴 것/뺄 것)
└── examples/
    └── kcd2-conversion-example.md   # 변환 예시 (킹덤 컴 딜리버런스 2)
```

## 설치

```bash
npx skills add rhino-ty/review-myblog-converter -g   # all projects (~/.claude/skills)
npx skills add rhino-ty/review-myblog-converter      # this project only (.claude/skills)
```

Or as a Claude Code plugin, from the [rhino-ty/skills](https://github.com/rhino-ty/skills) marketplace:

```
/plugin marketplace add rhino-ty/skills
/plugin install review-myblog-converter@rhino-ty
```

[vercel-labs/skills](https://github.com/vercel-labs/skills) CLI가 GitHub 레포에서 직접 SKILL.md를 가져와 Claude Code, Cursor, Codex 등 지원 에이전트에 설치한다. 그 밖의 옵션:

- `-a <agent>` — 특정 에이전트에만 설치 (예: `claude-code`)
- `--all` — 자동 확인 + 모든 에이전트에 설치

> 짝꿍 스킬도 같이 설치하면 워크플로우가 끝까지 연결됩니다:
> ```bash
> npx skills add rhino-ty/polymedia-review-skill
> ```

## 내 톤으로 바꾸기 (Make it yours)

**설치 직후 한 번 해야 한다.** [`ref/myblog-tone.md`](ref/myblog-tone.md) 는 이 저장소 작성자 한 사람의 블로그 톤을 담은 *예시*다. 바꾸지 않으면 누가 쓰든 작성자의 말투(후루꾸식 셀프디스 · 깐족, "미쳤다" 류 감탄, 작성자 시그니처 어휘)로 변환된다.

1. 설치된 `ref/myblog-tone.md` 를 연다
   - 전역 설치(`-g`): `~/.claude/skills/review-myblog-converter/ref/myblog-tone.md`
   - 프로젝트 설치: `.claude/skills/review-myblog-converter/ref/myblog-tone.md`
   - 다른 에이전트에 설치했다면 그 에이전트의 skills 폴더 아래 같은 상대 경로
2. 내가 발행한 블로그 글 2~3편을 에이전트에게 주고 이렇게 요청한다:
   "이 글들을 보고 `ref/myblog-tone.md` 를 내 블로그 톤으로 다시 써줘. 절 구성은 그대로 두고 내용만 바꿔줘"
3. 결과를 읽고 고친다. 특히 **근본 기준 · 살릴 것 · 뺄 것 · 시그니처 어휘** 는 직접 확인한다 (에이전트가 없는 말버릇을 지어낼 수 있다)
4. 맨 위 「이 파일은 예시다」 안내문을 지운다. 안내문이 남아 있으면 스킬이 변환 전에 톤 파일을 바꿀지 다시 묻는다

> 다시 설치하거나 업데이트하면 고친 파일이 덮어써질 수 있다. 내 톤 파일은 따로 사본을 둘 것.

## 사용 흐름

```
옵시디언 리뷰 노트 또는 자유 텍스트
  ↓
"이거 블로그용으로 변환해줘" / "내 블로그 톤으로"
  ↓
Step 1: 인풋 확인
  ↓
Step 2: 플랫폼 + 후킹 제목 3안 제안
  ↓
Step 3: 결정체 추출 (노트의 어디를 살리고 어디를 빼는가)
  ↓
Step 4: 사용자 톤으로 재작성
  ↓
Step 5: 이미지 자리 + 추신
  ↓
블로그 발행용 마크다운
```

## 트리거 발화 예시

- "이거 블로그용으로 변환해줘"
- "네이버 블로그/티스토리/벨로그용으로 써줘"
- "내 블로그 톤으로"
- "이 노트 가볍게 독자용으로"
- 옵시디언 리뷰 노트 첨부 + "블로그에 올리고 싶어"

### 트리거 키워드

```
블로그, 네이버 블로그, 티스토리, 벨로그, 변환, 톤, 후기, 글, 포스트,
리뷰 글, 독자용, 발행, 후킹 제목, 블로그 톤, 내 블로그, 마이 블로그
```

### 트리거하지 않는 경우

이 스킬은 *사용자 본인*의 한국어 블로그 톤 전용 변환기다. 다음 상황엔 작동하지 않는다:

- 옵시디언 노트 *작성* 자체가 필요한 경우 → [`polymedia-review-skill`](https://github.com/rhino-ty/polymedia-review-skill) 사용
- 단순 줄거리 요약·작품 정보 조회
- 학술적 평론·논문 형태
- 다른 사람의 블로그 톤 모방 (이 스킬은 사용자 본인 톤 전용)
- 영어·일본어 등 한국어 외 언어로의 변환
- SEO 목적의 대량 블로그 글 생성

## 톤 핵심 규칙

> 아래는 예시 톤(저장소 작성자)의 규칙이다. 내 톤은 [내 톤으로 바꾸기](#내-톤으로-바꾸기-make-it-yours) 참고.

✅ **살릴 것**

- 호흡 짧게 (단락 1~2문장)
- 정중체+반말 자유롭게 섞기
- 강도 있는 감탄 ("미쳤다", "지렸다") + *그 직후 근거*
- 약한 욕설 강조용 ("개", "ㅈㄴ" 1~2번)

❌ **뺄 것**

- em dash (`—`) — AI 티 가장 강함
- 평면 형용사 ("진짜 좋다", "정말 재밌다")
- 강한 욕설 ("시발", "씨발", "병신")
- 다른 블로거 시그니처 직접 차용 ("레지고", "끝." 등)

세부는 [`ref/myblog-tone.md`](ref/myblog-tone.md) 참조.

## 모델 권장

문체 모방 + 톤 변환은 강한 추론을 요구한다.

- ✅ 권장: 쓸 수 있는 가장 강한 모델 (the most capable model you have, e.g. Claude Opus)
- ❌ 비권장: Haiku, Flash, mini 등 경량 모델

Last verified: 2026-12

## 라이센스

MIT License. 자세한 내용은 [LICENSE](LICENSE) 참조.

## Credits

- 톤 가이드 학습 베이스: 후루꾸 블로그(영감) + 사용자 본인의 발행 글
- 짝꿍 스킬: [`polymedia-review-skill`](https://github.com/rhino-ty/polymedia-review-skill)
