# AI 지식 볼트 템플릿

매일 스쳐 가는 기사·자료·회의 메모를 **나만의 업무 지식**으로 쌓고, AI가 내 규칙대로 조사하고 정리하고 고쳐 쓰게 만드는 저장소 템플릿입니다.

- **원본은 Markdown 파일 하나하나**입니다. 특정 앱에 갇히지 않고, GitHub가 모든 변경을 이력으로 남깁니다.
- **AI를 움직이는 것은 규칙 문서**입니다. `CLAUDE.md`(볼트 전체 규칙)와 `.claude/skills/note/SKILL.md`(정리 절차)를 고치면 AI의 결과물이 바뀝니다.
- **들어온 것과 정리한 것을 나눕니다.** 소식·메모는 `00_Inbox/`에 날짜순으로 쌓고, 다시 볼 가치가 있는 것만 `10_Notes/` 노트로 올립니다.

## 3단계로 시작하기

1. **Use this template → Create a new repository** — 공개 범위는 반드시 **Private**.
2. `CLAUDE.md`에서 `✏️ 수정` 표시된 **세 군데만** 자기 업무에 맞게 고칩니다.
3. [Claude Code](https://claude.ai/code)에서 이 저장소를 열고 "○○를 조사해서 노트로 정리해 줘"라고 요청합니다.

GitHub를 써 본 적이 없다면 [docs/처음-시작하기.md](docs/처음-시작하기.md)부터 읽습니다(10분). 세미나 실습 순서는 [docs/실습-가이드.md](docs/실습-가이드.md)에 있습니다.

## 들어 있는 것

| 경로 | 무엇 |
|---|---|
| `CLAUDE.md` | AI가 이 저장소에서 가장 먼저 읽는 규칙 — 폴더·이름·머리말·출처·갱신 |
| `.claude/skills/note/SKILL.md` | 노트 정리 절차와 내보내기 전 점검 |
| `.claude/routines/weekly.md` | 매주 소식을 모으고 0~1건을 노트로 올리는 예약 루틴 프롬프트 |
| `_templates/` | 노트·위키·수집 메모 양식 |
| `docs/처음-시작하기.md` | GitHub가 처음인 분을 위한 준비물, 알아야 할 말 여덟 개, 첫 순서 |
| `docs/점검표.md` | AI가 쓴 노트를 믿기 전에 확인할 8가지 |
| `docs/예시-노트.md` | 양식을 다 채운 노트 한 편 (2026년 10월 FOMC 결과) — 완성된 모습을 먼저 보고 싶을 때 |
| `docs/루틴-붙이기.md` | 예약 루틴 등록과 첫 실행 확인 |
| `00_Inbox/` · `10_Notes/` · `90_Wiki/` | 수집 메모 · 노트 · 주제별 요약 |
| `LICENSE` | 이 템플릿 문서의 이용 조건(CC BY 4.0) |

## 폴더가 하는 일

```
00_Inbox/      스쳐 간 것을 일단 저장 (자동 수집은 00_Inbox/news/)
   │  다시 볼 가치가 있는 것만 올린다
   ▼
10_Notes/      주제별 노트 — 원문 링크·확인/추정 구분, 계속 갱신
   │  계속 지켜볼 주제는 요약한다
   ▼
90_Wiki/       주제별 살아 있는 요약 — 근거 노트를 [[링크]]
```

위키링크 `[[문서명]]`은 GitHub 화면에서는 글자로만 보입니다. 클릭해 따라가려면 저장소를 PC에 내려받아 [Obsidian](https://obsidian.md)에서 열면 됩니다. Obsidian이 없어도 AI는 링크를 따라 읽습니다.

## 만든 곳

[IFE Analytics](https://www.ifeanalytics.com)가 실제로 운영하는 지식 볼트(조사 문서 220여 편 — 2026년 12월 기준, 산업 뉴스 자동 수집, 거시경제 지표 대시보드 연동)의 구조를 처음 시작하는 분에게 맞게 줄인 것입니다. 공개 산업 리포트: <https://www.ifeanalytics.com/insights/industry/>

## 라이선스

이 템플릿의 문서(규칙 문서, 스킬, 양식, 안내 문서, 예시 노트)는 [크리에이티브 커먼즈 저작자표시 4.0 국제(CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ko)로 배포합니다. 출처만 밝히면 고쳐 쓰고, 회사 안팎에 다시 나눠도 됩니다.

- 출처 표시 예: “IFE Analytics, AI 지식 볼트 템플릿, https://github.com/IFEAnalytics/ai-knowledge-vault-template, CC BY 4.0”
- 이 템플릿으로 만든 내 저장소에 쌓는 노트는 내 것입니다. 복사된 `LICENSE`는 템플릿에서 온 문서에만 적용되며, 남에게 나눠 주지 않는 내 볼트라면 지워도 됩니다.
