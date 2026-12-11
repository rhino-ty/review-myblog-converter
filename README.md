# review-myblog-converter

> 1차 노트(옵시디언·Logseq·Notion·Bear·일반 마크다운 등)를 블로그 글(네이버 블로그·티스토리·벨로그)로 변환하는 AI agent skill.
> 한국어 블로그 전용. 기본 톤으로 바로 쓸 수 있고, 설정 파일로 *내* 톤 파일을 가리키면 같은 데이터를 내 말투로 다시 쓴다.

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
| 차원별 평점 인라인 | 추천/비추천 |
| 분석 + 감정 다 풀음 | *가장 박힌* 1~3개만 |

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
- **톤은 설정으로** — 중립 기본 톤이 들어 있고, `~/.config/review-myblog-converter/config.json` 이 가리키는 내 톤 파일이 있으면 그것을 따른다
- **AI 티 제거 규칙** — em dash, 평면 형용사, 클리셰 도입 차단
- **플랫폼별 미세 조정** — 네이버/티스토리/벨로그 각각의 결에 맞춤
- **자가 점검 체크리스트** — 발행 전 확인 항목

## 디렉토리 구조

```
review-myblog-converter/
├── SKILL.md                    # 5단계 워크플로우 + 트리거
├── ref/
│   └── default-tone.md         # 기본 톤 (살릴 것/뺄 것). 내 톤 파일의 절 구성 견본
└── examples/
    └── kcd2-conversion-example.md   # 기본 톤 변환 예시 (킹덤 컴 딜리버런스 2)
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

스킬에 들어 있는 [`ref/default-tone.md`](ref/default-tone.md) 는 특정인의 말투가 아닌 **중립 기본 톤**이다. 설정 없이도 바로 쓸 수 있다. 내 블로그 말투로 쓰고 싶으면 스킬 파일을 고치지 말고, 내 톤 파일을 따로 만들어 설정 파일로 가리킨다. 스킬을 다시 설치하거나 업데이트해도 내 파일은 그대로 남고, 내 말투가 공개 저장소에 섞이지 않는다.

1. 내 톤 파일을 만든다 (어디든 좋다. 옵시디언 노트도 된다). 내가 발행한 블로그 글 2~3편을 에이전트에게 주고 이렇게 요청한다:
   "이 글들을 보고 `ref/default-tone.md` 와 같은 절 구성으로 내 블로그 톤 파일을 써줘"
2. 결과를 읽고 고친다. 특히 **근본 기준 · 살릴 것 · 뺄 것 · 말버릇** 은 직접 확인한다 (에이전트가 없는 말버릇을 지어낼 수 있다)
3. 설정 파일 `~/.config/review-myblog-converter/config.json` 을 만든다 (환경 변수 `REVIEW_MYBLOG_HOME` 으로 폴더를 바꿀 수 있다):

```json
{
  "voice": "~/notes/리뷰 블로그 문체.md",
  "samples": ["~/notes/게임/리뷰/어떤 작품_블로그.md"]
}
```

| 키 | 뜻 |
|---|---|
| `voice` | 내 톤 파일. 있으면 기본 톤보다 우선한다. 빠진 절은 기본 톤으로 채운다 |
| `samples` | (선택) 내가 쓴 발행 글. 분량 · 호흡 · 말투의 감을 잡는 데 쓴다. 문장을 베끼지는 않는다 |

경로에는 `~` 와 `$HOME` 을 쓸 수 있다.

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
Step 4: 톤 파일(내 톤 또는 기본 톤)로 재작성
  ↓
Step 5: 이미지 자리 + 덧붙임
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

## 기본 톤 핵심 규칙

> 설정에 내 톤 파일이 있으면 그 규칙이 우선한다.

✅ **살릴 것**

- 글의 세 자리: 결정타 한 문장 · 시작점 · 작은 일화
- 호흡 짧게 (단락 1~3문장)
- 정중체 기본, 딱딱하지 않게 섞기
- 감탄에는 바로 뒤에 근거
- 점수 대신 추천 · 비추천

❌ **뺄 것**

- em dash (`—`): 한국어 글에서 기계 티가 가장 강함
- 본문 이탤릭, 이모지
- 알맹이 없는 형용사 ("진짜 좋다", "정말 재밌다")
- 클리셰 도입 · 마무리 ("오늘은 ~에 대해 알아보겠습니다")
- 노트에 없던 말버릇을 지어 넣기

세부는 [`ref/default-tone.md`](ref/default-tone.md) 참조.

## 모델 권장

문체 모방 + 톤 변환은 강한 추론을 요구한다.

- ✅ 권장: 쓸 수 있는 가장 강한 모델 (the most capable model you have, e.g. Claude Opus)
- ❌ 비권장: Haiku, Flash, mini 등 경량 모델

Last verified: 2026-12

## 라이센스

MIT License. 자세한 내용은 [LICENSE](LICENSE) 참조.

## Credits

- 짝꿍 스킬: [`polymedia-review-skill`](https://github.com/rhino-ty/polymedia-review-skill)
