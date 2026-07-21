# 나의 AI 워크스페이스

> 비개발자를 위한 AI 작업 환경
> 클로드가 나를 기억하는 곳

---

## 이게 뭔가요

Claude Code로 **내 컴퓨터의 폴더 하나를 통째로 AI의 기억**으로 쓰는 워크스페이스입니다.

채팅은 흘러가지만, 여기 쌓인 파일은 남습니다. 그래서 클로드를 열 때마다 처음부터 설명하지 않아도 됩니다.

**핵심**
- **파일이 곧 기억** — 정리된 게 남으면 다음에 그걸 그대로 씁니다
- **바로 쓸 수 있는 상태로 시작** — 빈 화면에서 시작하지 않습니다
- **스킬은 자연어로** — 명령어를 외울 필요 없이 한국어로 말하면 됩니다
- **위키는 복리로** — 지식이 쌓일수록 값이 커집니다

## 시작하기

### 0. 처음이라면 설치부터
- 맥 → `00-system/03-guides/설치-가이드-맥.md`
- 윈도우 → `00-system/03-guides/설치-가이드-윈도우.md`

### 1. 내려받기
```bash
git clone https://github.com/readygosw/my-ai-workspace
cd my-ai-workspace
```

### 2. Claude Code에서 열기
터미널에서 이 폴더로 들어가 `claude` 를 칩니다.

### 3. 첫 세팅

클로드에게 이렇게 말하세요.
```
워크스페이스 세팅해줘
```

`setup-workspace` 스킬이 대화로 다음을 진행합니다.

1. **프로필 작성** — CLAUDE.md의 "내 프로필"을 몇 가지 질문으로 채웁니다
2. **Python 환경** — 데이터 다루는 스킬용. 필요할 때만 하면 됩니다
3. **선택 도구 확인** — git 등이 깔려 있는지 봅니다
4. **첫 Daily Note** — 오늘 기록을 시작합니다

각 단계는 건너뛸 수 있고, 이미 된 건 알아서 넘어갑니다.

### 4. 그다음엔 이렇게 씁니다

```
오늘 daily note 만들어줘        # 하루 기록 시작
할 일 추가해줘: 안내문 쓰기      # todo
새 프로젝트 시작                # do-better-drive로 목적→완료 7단계
주간 리뷰                       # 한 주 종합
```

**처음이라면** → `00-system/03-guides/` 안의 사용법 문서부터 보세요.

## 폴더 구조

Johnny Decimal 방식입니다. 번호로 자리가 정해져 있어서, 새 파일이 생겼을 때 어디에 넣을지 3초 안에 정해집니다.

```
my-ai-workspace/
├── .claude/
│   ├── agents/        # 서브에이전트
│   └── skills/        # 스킬 (키워드 자동 트리거)
├── 00-inbox/          # 빠른 캡처 (20개 미만 유지)
├── 00-system/         # 템플릿·가이드·레지스트리
├── 10-projects/       # 활성 프로젝트 (끝이 있는 것)
├── 20-operations/     # 계속 도는 운영 업무
├── 30-knowledge/
│   ├── 00-wiki/       # 지식 위키
│   └── 37-claude-code/# Claude Code 관련 지식
├── 40-personal/
│   ├── 41-daily/      # Daily Notes
│   ├── 42-weekly/     # Weekly Reviews
│   ├── 43-ideas/      # 아이디어
│   └── 46-todos/      # 할 일
├── 50-resources/      # 참고 자료·첨부
└── 90-archive/        # 끝났거나 접은 것
```

## ⚠️ 내 워크스페이스는 비공개로

**이 저장소는 모두에게 열린 공개 템플릿입니다.** 받아가서 쓰는 건 자유지만, 여기에 내 업무 내용이 쌓이기 시작하면 **내 것은 비공개로 두어야 합니다.**

가장 간단한 방법은 **인터넷에 안 올리는 것** — 내 컴퓨터에만 두고 씁니다. 백업이 필요해지면 그때 비공개 저장소로 만드세요. `setup-workspace` 스킬이 세팅할 때 저장 위치를 확인하고 알려줍니다.

## 스킬 — 무엇을 언제 배우나

29개가 다 들어 있지만, 6주 과정에서 실제로 다루는 건 아래입니다. 나머지는 **필요해질 때** 꺼내 쓰면 됩니다.

| 주차 | 배우는 것 | 스킬 |
|---|---|---|
| 1주 | 환경을 세팅한다 | `setup-workspace` · `daily-note` |
| 2주 | 일을 구조화한다 | `todo` · `todos` · `daily-review` · `weekly-synthesis` |
| 3주 | 반복 업무를 명령으로 | `idea` · `thinking-partner` (가벼운 스킬의 표본) |
| 4주 | 스킬을 직접 만든다 | 스킬 29종 해부 · `hwpxskill`(한글 공문) |
| 5주 | 복잡한 일도 맡긴다 | `do-better-drive`(7단계) · `decompose`·`execute`·`integrate` · 에이전트 5종 |
| 6주 | 만들어서 내보낸다 | `dashboard-prd` · `webapp-prd` |

**필요할 때 꺼내 쓰는 것** — 문서 변환(`pdf-to-md`·`md-to-pdf`·`csv-clean`·`excel-to-csv`·`transcript-organizer`) / 위키(`wiki-ingest`·`wiki-lint`) / 연동(`kakao-read`·`notion-handler`·`web-crawler-ocr`·`review-analyzer`·`ko-geo`) / 관리(`doc-updater`·`ripple`)

## 내 세계 사전

`00-system/08-registry/내-세계-사전.yaml` 은 **나만 아는 것들이 사는 곳**입니다.

처음엔 비어 있는 게 정상입니다. 쓰다가 *"이건 항상 이렇게 해줘"* 하고 고쳐주는 순간이 오면, 그 교정을 여기 한 줄로 적습니다. **그때부터 영구 규칙이 됩니다.**

스킬 파일에는 개인 데이터가 한 글자도 없습니다. 전부 여기서 옵니다. 그래서 스킬은 남에게 그대로 줄 수 있고, 개인화는 각자 쌓입니다.

## 출처와 감사

이 워크스페이스는 **이림(hovoo) 대표의 [do-better-workspace-v2](https://github.com/Rhim80/do-better-workspace-v2)를 베껴서** 우리 교육용으로 옮긴 것입니다. 폴더 구조·스킬·설계 사상 전부 그의 것입니다. (MIT)

그가 밝힌 원천도 그대로 옮깁니다.
- [Claudesidian](https://github.com/heyitsnoah/claudesidian) by Noah Brier — PKM 아이디어 원형
- [Karpathy on LLM Wiki](https://x.com/karpathy) — Wiki 복리 구조 영감
- 7단계 지휘자(`do-better-drive`) = gstack (Garry Tan, YC) 포팅 — 이림 대표 본인 명시

## 라이선스

MIT (원본과 동일).
