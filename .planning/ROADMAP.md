# Roadmap: 금동윤슬 (AUREA-LUME)

## Overview

백제 금동대향로를 현대 기술로 재해석한 스마트 오브제를 단계적으로 개발한다.
하드웨어(기구/전자) → 펌웨어 → HA 연동 → 통합 검증 순서로 진행하며,
각 서브시스템을 독립적으로 설계·검증한 뒤 최종 통합한다.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: 회전 메커니즘** - 저소음 360도 회전 기구 설계 및 검증
- [ ] **Phase 2: 조명 시스템** - 내부 투광형 LED 광학 설계 및 회로
- [ ] **Phase 3: 발향 시스템** - PTC 가열 소자 기반 발향 모듈 설계
- [ ] **Phase 4: PCB 설계** - ESP32 기반 통합 제어 기판 설계
- [ ] **Phase 5: 펌웨어** - ESP32 로컬 제어 로직 (회전/조명/발향 통합)
- [ ] **Phase 6: HA 연동** - Home Assistant 통합 및 자동화 설정
- [ ] **Phase 7: 통합 조립 및 튜닝** - 전체 시스템 조립, 검증, 마무리

## Phase Details

### Phase 1: 회전 메커니즘
**Goal**: 저소음 360도 연속 회전이 가능한 기구부 설계 완성
**Depends on**: Nothing (first phase)
**Requirements**: REQ-회전
**Success Criteria** (what must be TRUE):
  1. 360도 연속 회전 가능 (끊김 없음)
  2. 정상 동작 시 소음이 허용 수준 이하
  3. 회전 속도 조절 가능 (최소 3단계)
  4. 오브제 무게를 안정적으로 지지
**Plans**: 1 plan (4 waves)
Plans:
- [ ] 01-PLAN.md — 기구부 설계, 제작, 검증 (BOM/CAD/조립/통합 테스트)

### Phase 2: 조명 시스템
**Goal**: 내부에서 외부로 투광하는 LED 조명 시스템 설계 완성
**Depends on**: Phase 1
**Requirements**: REQ-조명
**Success Criteria** (what must be TRUE):
  1. 내부 투광으로 금동대향로 질감 표현 가능
  2. 밝기 및 색온도 제어 가능
  3. 회전 중에도 안정적으로 전원 공급 (슬립링 또는 무선)
  4. 발열 안전 기준 충족
**Plans**: TBD

### Phase 3: 발향 시스템
**Goal**: PTC 가열 기반 발향 모듈 설계 및 안전성 검증
**Depends on**: Phase 1
**Requirements**: REQ-발향
**Success Criteria** (what must be TRUE):
  1. PTC 소자로 향 발산 가능
  2. 과열 방지 안전 회로 동작
  3. 발향 강도 제어 가능
  4. 향 카트리지 교체 가능한 구조
**Plans**: TBD

### Phase 4: PCB 설계
**Goal**: ESP32 기반 모든 서브시스템을 통합 제어하는 기판 설계
**Depends on**: Phase 2, Phase 3
**Requirements**: REQ-PCB
**Success Criteria** (what must be TRUE):
  1. 기 승인된 ESP32 모듈 탑재
  2. 회전/조명/발향 모두 제어 가능한 인터페이스
  3. 전원 회로 안전 설계 (보호 회로 포함)
  4. 펌웨어 업로드 인터페이스 제공
**Plans**: TBD

### Phase 5: 펌웨어
**Goal**: ESP32에서 회전/조명/발향을 통합 제어하는 펌웨어 개발
**Depends on**: Phase 4
**Requirements**: REQ-펌웨어
**Success Criteria** (what must be TRUE):
  1. 회전/조명/발향 각각 독립 제어 가능
  2. HA 연동을 위한 MQTT/API 인터페이스 제공
  3. 전원 켜짐 시 기본 동작 설정 가능
  4. OTA 업데이트 지원
**Plans**: TBD

### Phase 6: HA 연동
**Goal**: Home Assistant에서 전체 시스템 제어 및 자동화 구성
**Depends on**: Phase 5
**Requirements**: REQ-HA
**Success Criteria** (what must be TRUE):
  1. HA에서 회전/조명/발향 개별 제어 가능
  2. 자동화 시나리오 (예: 일출 조명, 저녁 발향) 동작
  3. HA 대시보드에 상태 표시
  4. 로컬 네트워크에서만 동작 (클라우드 의존 없음)
**Plans**: TBD

### Phase 7: 통합 조립 및 튜닝
**Goal**: 모든 서브시스템 통합 조립, 최종 검증 및 마무리
**Depends on**: Phase 6
**Requirements**: REQ-통합
**Success Criteria** (what must be TRUE):
  1. 모든 서브시스템이 통합 상태에서 정상 동작
  2. 장시간(8시간+) 연속 동작 안정성 확인
  3. 케이블 정리 및 내부 조립 완성도
  4. HA 자동화 시나리오 최종 동작 확인
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. 회전 메커니즘 | 0/1 (Wave 0 실행중, T-0-2 checkpoint 대기) | In Progress | - |
| 2. 조명 시스템 | 0/TBD | Not started | - |
| 3. 발향 시스템 | 0/TBD | Not started | - |
| 4. PCB 설계 | 0/TBD | Not started | - |
| 5. 펌웨어 | 0/TBD | Not started | - |
| 6. HA 연동 | 0/TBD | Not started | - |
| 7. 통합 조립 및 튜닝 | 0/TBD | Not started | - |
