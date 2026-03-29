---
phase: 1
slug: 회전-메커니즘
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-29
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.
> **Note:** Hardware/mechanical phase — no automated test framework. All verification is manual/physical.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Manual inspection + physical measurement |
| **Config file** | none |
| **Quick run command** | Visual inspection + manual rotation check |
| **Full suite command** | All manual verifications below |
| **Estimated runtime** | ~30 minutes per full check |

---

## Sampling Rate

- **After each assembly step:** Run quick rotation + visual check
- **After each plan wave:** Run full manual verification suite
- **Before `/gsd:verify-work`:** All manual verifications must pass
- **Max feedback latency:** N/A (hardware iteration cycle)

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | Verification Method | Status |
|---------|------|------|-------------|-----------|-------------------|---------------------|--------|
| 1-01-01 | 01 | 1 | REQ-회전 | manual | none | 360도 연속 회전 끊김 없음 확인 | ⬜ pending |
| 1-01-02 | 01 | 1 | REQ-회전 | manual | none | 소음 측정 (스마트폰 앱 dB 측정) | ⬜ pending |
| 1-01-03 | 01 | 1 | REQ-회전 | manual | none | PWM 3단계 속도 변화 확인 | ⬜ pending |
| 1-01-04 | 01 | 1 | REQ-회전 | manual | none | 500g~1kg 하중 지지 안정성 확인 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] 부품 조달 완료 (모터, 베어링, 슬립링, 모터드라이버)
- [ ] 3D 프린팅 파일 준비 (모터 마운트, 베어링 홀더)
- [ ] 기본 전기 연결 테스트 환경 (5V/12V 전원, ESP32 or 임시 PWM 신호원)

*하드웨어 페이즈 특성상 소프트웨어 Wave 0 없음. 위 사전 준비가 충족되어야 구현 가능.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| 360도 연속 회전 끊김 없음 | REQ-회전-1 | 물리적 회전 동작 | 전원 인가 후 30분 이상 연속 회전 관찰, 걸림/진동 없음 확인 |
| 소음 허용 수준 이하 | REQ-회전-2 | 소음은 물리 측정 필요 | 스마트폰 dB 미터 앱으로 30cm 거리 측정, 목표 55dB(A) 이하 (참고: 1m 거리 값도 함께 기록) |
| 회전 속도 3단계 | REQ-회전-3 | PWM 듀티비 변화 시각 확인 | 저/중/고속 각각 1분 이상 구동, 명확한 속도 차이 확인 |
| 하중 지지 안정성 | REQ-회전-4 | 실제 하중 물리 테스트 | 500g 추 올린 후 회전 안정성 확인, 베어링 유격 없음 |
| 슬립링 전기 연속성 | REQ-회전-연결 | 회전 중 전기 연결 물리 테스트 | 회전 중 LED 전원(5V) 슬립링 통과 확인, 단절 없음 |
| 동축 정렬 검증 | REQ-회전-진동 | 육안+진동감 확인 | 고속 회전 시 편심 진동 없음, 수직축 일치 확인 |

---

## Validation Sign-Off

- [ ] 모든 수동 검증 항목 통과
- [ ] 소음 측정값 기록 (dB)
- [ ] 하중 테스트 결과 기록
- [ ] 슬립링 전기 연속성 확인
- [ ] 30분+ 연속 동작 안정성 확인
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
