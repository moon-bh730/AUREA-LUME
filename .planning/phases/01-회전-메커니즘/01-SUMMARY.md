---
phase: 01-회전-메커니즘
plan: 01
subsystem: rotation-mechanism
tags: [hardware, bom, procurement, motor, bearing, slip-ring, drv8833]
dependency_graph:
  requires: []
  provides: [BOM.md, 부품-주문-목록]
  affects: [phase-01-wave1-cad, phase-01-wave1-bench-test]
tech_stack:
  added: [JGA25-370-motor, DRV8833-driver, lazy-susan-100mm, slip-ring-4ch, PETG]
  patterns: [동축-직결-구조, PWM-25kHz, 하중-분리-설계]
key_files:
  created:
    - .planning/phases/01-회전-메커니즘/BOM.md
  modified: []
decisions:
  - "DRV8833 채택 — 3.3V GPIO 직결 가능, MOSFET 기반 0.18V 전압강하, L298N 대비 발열 최소"
  - "슬립링 4채널 φ12~15mm 즉시 주문 필요 — 20일 리드타임이 크리티컬 패스"
  - "터렛 베어링 100mm 선택 — 하중 용량 136kg, 오브제 예상 질량(1kg) 대비 여유율 충분"
  - "PWM 25kHz 설정 필수 — ESP32 LEDC 기본값 5kHz는 가청 소음 발생"
metrics:
  duration: "약 2분"
  completed_date: "2026-03-29"
  tasks_completed: 1
  tasks_total: 1
  files_created: 1
  files_modified: 0
---

# Phase 1 Plan 01: BOM 확정 및 부품 조달 준비 Summary

BOM.md에 회전 메커니즘 Core 5종·지원 5종 전 부품 규격, 구매처, 가격, 리드타임을 정의하고 슬립링 즉시 주문 필요성을 명시했다.

---

## What Was Built

Phase 1 회전 메커니즘 구현에 필요한 전체 부품 목록(BOM)을 작성했다.

- Core 부품 5종과 지원 부품 5종의 규격, 수량, 구매처, 예상 가격, 리드타임 기록
- 주문 우선순위 정의: 슬립링(AliExpress, 20일 리드타임)을 1순위 즉시 주문으로 지정
- 주문 추적 테이블 구성 (주문번호, 도착일 기록 가능 구조)
- 슬립링 구매 시 필수 확인사항 체크리스트 포함 (내경, 외경, 채널 전류 용량)
- 설계 결정 참조 기술 기준 첨부 (PWM 25kHz 주의사항 포함)

---

## Tasks Completed

| Task | Name | Commit | Files |
|------|------|--------|-------|
| T-0-1 | BOM 확정 및 부품 주문 | 16e353f | .planning/phases/01-회전-메커니즘/BOM.md |

---

## Checkpoint Reached

**Task T-0-2: 부품 주문 실행** — `type="checkpoint:human-action"` (blocking)

이 태스크는 사용자가 직접 AliExpress 및 국내 쇼핑몰에서 부품을 실제 주문해야 한다. 자동화 불가.

---

## Deviations from Plan

None — 계획대로 실행되었다.

---

## Known Stubs

None — BOM.md는 완전한 부품 목록을 제공한다. 주문 추적 테이블의 주문번호/도착일은 실제 주문 후 채워질 예정이며, 이는 의도된 구조다.

---

## Next Steps (Wave 1 — 부품 도착 후)

T-0-2 완료(모든 부품 주문) 후 병렬 진행:

1. **T-1-1: 기구부 3D CAD 모델 설계** — Fusion 360 또는 Onshape로 motor-mount, bearing-plate, top-plate, base-assembly 설계
2. **T-1-2: DRV8833 + 모터 전기 벤치 테스트** — pwm_speed_test.ino 작성 및 브레드보드 검증

슬립링은 20일 후 도착 예정. 국내 부품(모터, DRV8833, 베어링) 도착(1~3일) 후 Wave 1 시작 가능.

---

## Self-Check: PASSED

- [x] `.planning/phases/01-회전-메커니즘/BOM.md` 존재 확인
- [x] Commit `16e353f` 존재 확인
- [x] Core 부품 5종 모두 기록됨 (C-01 ~ C-05)
- [x] 지원 부품 5종 모두 기록됨 (S-01 ~ S-05)
- [x] 각 부품에 규격, 수량, 구매처, 가격, 리드타임, 주문 상태 컬럼 포함
