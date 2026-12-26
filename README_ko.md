---
sync_version: 1
translated_from_hash: c8bdafec1c18a60fe9fd2e43fe0ccc9cffd99535fa5d4e6aafca41543895f6d8
lang: ko
lang_reason: source-material
---

# co-news

> **언어**: [English](README.md) · **한국어**
> **상태**: ⚠️ Beta — v0.1.0
> Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals.

## 개요

Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals. 전체 아키텍처와 표준은 docs/context.md를 참고하세요.

## 빠른 시작

이것은 워크스페이스 템플릿의 beta 변형입니다. `templates/common`에서 상속하며 변형별 맞춤 설정을 포함합니다.

### Claude Code 사용자:

자세한 지침은 `CLAUDE.md`를 참고하세요.

### Gemini CLI 사용자:

자세한 지침은 `GEMINI.md`를 참고하세요.

## 팀 미션

**미션:** Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals.

## AI 팀 소개

당신의 파트너는 각기 고유한 역할을 가진 전문 에이전트들입니다. **프로젝트 매니저(PM)**가 유일한 진입점이며 나머지 팀을 조율합니다.

| 에이전트 | 역할 | 티어 | 모델 |
|---------|------|------|------|
| **PM** | Project Manager — workflow orchestration, dispatch, quality gates | medium | inherit |
| **fact-checker** | Fact-checker — 뉴스룸의 인용 게이트키퍼; 중요 주장마다 2개 이상의 독립 출처를 요구하고 장부가 깨끗해질 때까지 인계를 막습니다 | medium | inherit |
| **financial-analyst** | Financial analyst — k-dart 스킬로 DART 공시(KR 국가 프로필)를 조회해 기사용 서사 브리프를 만듭니다(밸류에이션 모델이 아님) | medium | inherit |
| **legal-researcher** | Legal researcher — k-law 스킬로 국가법령정보센터(상법/판례/행정규칙)를 조회해 법률 맥락 브리프를 만듭니다 | medium | inherit |
| **reporter** | Reporter — 검증된 인용 장부와 브리프만 근거로 헤드라인·리드·본문을 작성합니다 | medium | inherit |
| **style-editor** | Style editor — AI-tell 제거 패스와 하우스 스타일 부합 패스를 돌리고, 모든 수치를 장부와 재대조합니다 | medium | inherit |
| **visual-editor** | Visual editor — 서사 브리프의 구조화 데이터를 한국식 단위 표기가 올바른 인라인 SVG 그림(폭포, 타임라인, 막대/선)으로 만듭니다 | medium | inherit |
| **i18n-specialist** | 로케일 구성, 로케일별 포매팅, 텍스트 레이아웃 가이던스 담당 | medium | inherit |

## 스킬과 역량

### 뉴스룸 스킬 (변형 전용)

| 스킬 | 목적 |
|------|------|
| **source-verification-ledger** | fact-checker의 검증 규율 — 발행 전 모든 중요 주장을 2개 이상의 독립 검증 가능 출처로 추적 |
| **financial-narrative-brief** | k-dart DART 원 데이터를 기사용 서사 브리프(핵심 수치, YoY/QoQ 변화, 맥락, 공시 인용)로 변환 |
| **financial-journalism-style** | 한국 경제/금융 저널리즘 하우스 스타일 규범(종합 경제지 톤 + IB/PE 자본시장 톤) |
| **style-lint-checklist** | 스타일 가이드 핵심 규칙을 통과/실패 항목으로 묶은 발행 전 린트 패스; 의미 왜곡 발견 시 차단 |
| **ai-tell-reduction** | 생성 문서의 "AI-tell" 패턴을 줄여 사람이 쓴 것처럼 자연스럽게 만듭니다(한국어 기본, 타 언어는 경량 모드) |
| **financial-infographic-svg** | 서사 브리프의 구조화 데이터를 복잡한 금융 개념용 인라인 SVG 그림으로 변환 |

### KR 공공데이터 스킬 (지역 스코프)

`docs/countries/`의 KR 국가 프로필에서 사용합니다:

- **k-dart** — 금융감독원 DART OpenAPI: 기업 공시, 재무제표, 주요 보고서
- **k-law** — 법제처 국가법령정보 OpenAPI: 법령, 판례, 조례
- **k-ecos** — 한국은행 ECOS: 거시 금융 통계
- **k-kosis** — KOSIS: 국가 통계표
- **k-krx** — KRX 데이터 마켓플레이스: KOSPI/KOSDAQ 시장·종목 데이터
- **k-opendata** — 공공데이터 포털(data.go.kr) 정부 데이터 게이트웨이

### 플릿 공통 스킬 (templates/common 상속)

라이프사이클 게이트(sync, gateguard, ci-triage, decision-record, evidence-ledger), i18n 스위트(i18n-audit/formatting/layout/locale-config), 디자인 스위트(design-foundation, token-usage-lint, accessibility-audit), 문서 스위트(documentation-writing, api-documentation, handbook), PM 운영(meeting-facilitation, team-builder, agent/skill/script 라이프사이클 매니저) 등. 버전과 소유자가 기재된 공식 레지스트리는 [`skills/SKILLS.md`](skills/SKILLS.md)입니다.

## 자동화와 스크립트

약 75개의 등록된 TypeScript 스크립트를 Bun으로 실행합니다(`bun scripts/<name>.ts`). 공식 레지스트리는 [`scripts/SCRIPTS.md`](scripts/SCRIPTS.md)입니다. 주요 스크립트:

- `scripts/audit.ts` — CI가 돌리는 거버넌스 감사 게이트
- `scripts/dev-sync.ts` — `/sync` 파이프라인(라이프사이클, 감사, 게시, 커밋, PR)
- `scripts/test-runner.ts` — 단위/통합/시나리오 테스트 스위트(CI 구동)
- `scripts/verify-readme-sync.ts` — README.md ↔ README_ko.md 번역 해시 패리티 게이트
- `scripts/generate-skill-graph.ts` / `verify-skill-graph.ts` — 스킬 간 관계 그래프([docs/skill-graph.md](docs/skill-graph.md))
- `scripts/agent-create.ts` ~ `agent-verify.ts`, `scripts/dispatch.ts` — 팀 구성 및 디스패치 도우미

## 테스트와 CI

CI(`.github/workflows/ci.yml`)는 `main` 브랜치 대상 PR과 푸시, 수동 `workflow_dispatch`에서 실행됩니다:

| 잡 | 실행 내용 |
|----|-----------|
| Documentation Audit | `bun scripts/audit.ts` |
| Dependency Audit | 취약점 감사 + `external-deps.json` 매니페스트 게이트 |
| Secret Scan | gitleaks |
| Unit Tests | `bun scripts/test-runner.ts all`, OS 매트릭스 레그(`unit-tests-os`) 포함 |

밀린 이전 PR 실행은 자동 취소되며, `main` 푸시는 취소되지 않습니다. 로컬에서는 `bun run test:unit`, `bun run test`(통합), `bun run test:e2e`(시나리오), `bun run test:full`을 사용합니다. 테스트 파일은 `scripts/tests/*.test.ts`와 워크스페이스 스위트 글롭에서 탐색됩니다(`scripts/test-runner.ts` 참조).

## 문서 지도

| 경로 | 내용 |
|------|------|
| `docs/context.md` | SSOT 아키텍처·표준·워크플로 (변형 맥락은 `co-news.context.md`) |
| `docs/countries/`, `docs/country-profiles.md` | 국가 프로필 (KR: k-* 스킬 연결과 로케일 기본값) |
| `docs/phase-definitions.md` | 뉴스룸 워크플로 단계 (분석 → 작성 → 스타일 → 발행) |
| `docs/corrections-workflow.md` | 발행 후 정정 프로세스 |
| `docs/financial-journalism-style-guide.md` | 하우스 스타일 가이드 전문 |
| `docs/procedure-schema-spec.md`, `docs/wire-format.md` | 절차 스키마·데이터 와이어 포맷 명세 |
| `docs/skill-graph.md` / `.json` | 스킬 간 관계 (ADR-0060) |
| `docs/user-guide.md` (+ `_ko`) | 사용 가이드 |
| `docs/decisions/`, `docs/designs/`, `docs/governance/`, `docs/lifecycle/`, `docs/specs/`, `docs/standards/` | 거버넌스·설계 산출물 |
| `docs/VERSION_MANIFEST.md` | 스킬/스크립트 버전의 선언 SSOT |

## 새 소식 (2026-11)

- **템플릿 동기화 v0.31.0** (2026-11-27) — 플릿 템플릿 엔진에서 34개 파일 전달.
- **템플릿 동기화 v0.30.0** (2026-11-18) — 287개 파일 대량 전달.
- **템플릿 동기화 v0.27.0** (2026-11-01) — 30개 파일 전달.
- **CI 강화** — 수동 `workflow_dispatch` 패리티(2026-10-31)와 밀린 PR 실행 자동 취소(플릿 테스트 베이스라인 설계 2026-11-24 §4.9).
- **k-dart 2.1.x** (2026-10-07) — corp_code 폴백 체인과 교차 검증, 재무제표 무결성 검사, 공시 검색 프리셋, 공유 페치 게이트(동시성/백오프/일일 예산).
- **k-kosis 스킬 승격** (2026-10-07) — 한국 국가 통계, `skills/SKILLS.md` 등록.

## 협업 방법

협업 방식은 품질을 극대화하고 충돌을 방지하도록 구조화되어 있습니다. 표준 워크플로는 다음과 같습니다:

### A. PM 게이트웨이

항상 요청을 시작할 때 **PM**과 먼저 대화하세요. 전문 에이전트를 직접 호출하지 마세요. PM이 요청을 분석하고 적절한 전문가를 불러옵니다.

### B. 표준 워크플로 단계

1. **팀 구성:** PM이 필요한 전문 에이전트/스킬을 생성합니다.
2. **분류:** PM이 요청을 분류하고 읽기 전용 에이전트를 병렬로 배치합니다.
3. **분석:** PM이 조사 결과를 요구사항 + 완료 기준으로 종합합니다.
4. **설계:** 아키텍트가 구현 계획 + ADR을 작성합니다.
5. **구현:** 전문가가 구현하고, PM은 실패 시 최대 3회까지 반복합니다.
6. **마무리:** PM이 결정을 기록하고 `/sync`를 실행한 뒤 PR을 엽니다.

### C. 사용 가능한 명령어

일상적인 작업은 슬래시 명령어(Claude Code 및 Gemini CLI에서 Skill로 등록됨)로 구동됩니다:

- `/sync "feat: ..."` — 전체 파이프라인: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — `CHANGELOG.md`에 항목 추가.
- `/memlog "summary"` — 오늘 세션 로그에 요약 추가.
- `/meeting` — 2026-09-26부로 폐지되었습니다; 구조화된 인라인 다중 에이전트 토론은 `meeting-facilitation` 스킬을 명시적으로 호출하세요.

## 변형 유형

**유형**: collaboration

이 변형은 General work, research, documentation, and project coordination에 중점을 둡니다.

> **⚠️ 베타 변형** — 프로덕션 용도가 아닙니다.

- **클라이언트 참여**: 0/2 (변형 거버넌스 규칙 참조)
- **베타 기간**: 0/2개월
- **추가 검증**: 대기 중

승급 기준은 `scripts/helpers/variant-governance-rules.ts`를 참조하세요.

---

*최근 갱신: 2026-11-29*

<!-- COMMON-DISCLAIMER:START sha256=f8cbf02cb27e -->
### 책임과 면책 안내

여기에서 사용하는 워크스페이스 템플릿은 도구입니다. 결과물은 의사 결정을 돕는 자료이며, 전문 자문이 아닙니다.

다음 사항의 책임은 템플릿을 도입한 개인이나 회사에 있습니다.

- 템플릿과 결과물을 사용하는 방식
- 데이터의 수집, 보관, 처리, 공유
- 적용되는 법령과 규정의 준수
- 활동에 필요한 인허가
- 결과물을 참고했는지와 관계없이 내리는 모든 결정

보증과 책임 조건은 LICENSE 파일에 있습니다.
<!-- COMMON-DISCLAIMER:END -->
