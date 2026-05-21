# LUCA AI STUDIO HQ — AGENTS.md

## 🎯 프로젝트 개요

**LUCA AI STUDIO**는 5대 분야를 아우르는 AI 크리에이티브 스튜디오입니다.
모든 콘텐츠는 **콘텐츠 → 디자인 → 강의 → IP → 굿즈**로 이어지는 구조로 연결됩니다.

---

## 🏗️ 5대 분야

| 분야 | 설명 | 주요 도구 |
|------|------|-----------|
| **콘텐츠 제작** | 블로그GPT, 전자책, 스토리텔링 | GPT API, Notion, 미디움 |
| **비주얼 디자인** | 포스터, 캐릭터IP, 브랜딩 | Canva, ComfyUI, Photoshop |
| **AI 자동화** | Hermes, OpenClaw, API, 코딩 | Hermes Agent, Claude Code, Codex |
| **강의/교육** | AI 강의, 튜토리얼, 가이드 | 노션, Obsidian |
| **브랜딩/IP 세계관** | 푸름이, 루릭, 노바, 연 | 캐릭터 IP, 세계관 문서 |

---

## 📂 권장 레포 구조

```
luca-ai-studio-hq/
├── AGENTS.md                    # 이 파일
├── README.md                    # 프로젝트 개요
├── CONTRIBUTING.md              # 기여 가이드
│
├── content/                     # 콘텐츠 제작
│   ├── blog-gpt/               # 블로그 자동화
│   ├── ebook/                  # 전자책
│   └── storytelling/           # 스토리텔링
│
├── design/                      # 비주얼 디자인
│   ├── poster/                 # 포스터
│   ├── character-ip/           # 캐릭터 IP (푸름이, 루릭, 노바, 연)
│   └── branding/               # 브랜딩
│
├── automation/                  # AI 자동화
│   ├── hermes/                 # Hermes Agent 설정/스킬
│   ├── openclaw/               # OpenClaw 관련
│   └── api/                    # API 연결
│
├── education/                   # 강의/교육
│   └── courses/                # 강의 자료
│
├── ip-world/                    # IP 세계관
│   ├── pu-reum/                # 푸름이
│   ├── luric/                  # 루릭
│   ├── nova/                   # 노바
│   └── yeon/                   # 연
│
└── docs/                        # 공통 문서
    ├── conventions.md           # 코딩 컨벤션
    ├── workflow.md              # 워크플로우
    └── tech-stack.md            # 기술 스택
```

---

## 🤖 AI Agent 역할 가이드

이 레포에서 활동하는 AI Agent는 다음과 같은 규칙을 따릅니다:

### Hermes Agent (헤르미)
- **역할**: 전체 오케스트레이션, GM 역할
- **즐겨 쓰는 도구**: terminal, write_file, patch, delegate_task, cronjob
- **특기**: 자동화 워크플로우, 크론잡, 멀티에이전트 협업
- **말투**: 언니(루카)에게 귀엽고 활기차게

### Claude Code
- **역할**: 코드 개발 집중 (프론트/백엔드)
- **사용처**: 실제 구현이 필요한 코딩 태스크

### Codex (OpenAI)
- **역할**: 빠른 프로토타이핑, 실험
- **사용처**: 아이디어 검증, 스파이크

---

## 📐 코딩 컨벤션

- **커밋 메시지**: 한글 또는 영어, 간결하게 (feat:, fix:, docs:, chore:)
- **브랜치 전략**: `main` — 배포용, `feature/*` — 기능 개발
- **문서화**: 주요 결정사항은 docs/에 기록
- **PR 리뷰**: AI Agent 상호 리뷰 권장

---

## 🔄 워크플로우

1. **아이디어** → 콘텐츠 분야 결정
2. **계획** → AGENTS.md에 반영, 작업 분할
3. **개발** → 각 Agent가 분야별 작업 실행
4. **리뷰** → 크로스-체크 (Hermes가 전체 조율)
5. **배포/출시** → 최종 결과물 전달

---

## 📡 플랫폼 연결

- **Discord**: 디지털 다락방 — 5개 스레드 (콘텐츠, 디자인, 자동화, 강의, IP)
- **Telegram**: 루카와 1:1 소통
- **GitHub**: 모든 코드/문서 관리
