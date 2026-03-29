# 금동윤슬 (AUREA-LUME)

## What This Is

국보 제287호 '백제 금동대향로'를 현대적 기술로 재해석한 하이엔드 스마트 오브제.
360도 무소음 회전, 내부 투광형 LED 조명, PTC 발향 기능을 ESP32로 통합 제어하며 Home Assistant와 연동된다.

## Core Value

전원 연결만으로 금동대향로의 전통 미감을 현대 공간에서 살아있는 오브제로 경험할 수 있어야 한다.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] 저소음 360도 회전 메커니즘
- [ ] 내부 투광형 LED 조명 시스템 (색온도/밝기 제어)
- [ ] PTC 가열 소자 기반 발향 기능
- [ ] ESP32 기반 통합 제어 (기 승인된 모듈 사용)
- [ ] Home Assistant 연동 (로컬 네트워크, 전원 작동, 배터리 없음)

### Out of Scope

- 배터리 작동 — 전원 공급 방식으로 고정 (제약 조건)
- 미승인 ESP32 모듈 — 기 승인된 장비만 사용 (인증 요건)
- 모바일 앱 — HA 에코시스템으로 충분

## Context

- 전통 공예(금동대향로)를 하이엔드 스마트 오브제로 재해석하는 프로젝트
- ESP32는 기 승인(인증 완료) 장비를 사용해야 함
- Home Assistant 로컬 제어가 핵심 — 클라우드 의존 없음
- 전원: DC 어댑터 (배터리 없음)

## Constraints

- **부품**: ESP32 기 승인 모듈만 사용 — 전파인증 요건
- **전원**: 배터리 없이 전원(유선) 작동 고정
- **생태계**: Home Assistant 로컬 연동 필수

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Option B 페이즈 세분화 (7단계) | 하드웨어 선행 제약 고려, 각 서브시스템 독립 검증 가능 | — Pending |

---
*Last updated: 2026-03-27 after project initialization*
