# Phase 1: 회전 메커니즘 - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-03-29
**Phase:** 01-회전-메커니즘
**Areas discussed:** Claude's Discretion (사용자가 전 항목 Claude 판단 위임)

---

## 모터 방식

| Option | Description | Selected |
|--------|-------------|----------|
| 스텝모터 + 마이크로스텝 드라이버 | 정밀 위치 제어 가능, 저속 소음 있음 | |
| DC 기어드모터 + PWM | 저속 연속 회전 조용함, 제어 단순 | ✓ |
| BLDC + FOC 드라이버 | 가장 조용하고 효율적, 제어 복잡도 높음 | |

**User's choice:** Claude 판단 위임 → DC 기어드모터 + PWM 채택
**Notes:** 장식용 오브제의 저속 연속 회전에 가장 실용적인 선택.

---

## 회전 지지 구조

| Option | Description | Selected |
|--------|-------------|----------|
| 터렛 베어링(Lazy Susan) | 수직 하중 지지 + 자유 회전, 기성품 풍부 | ✓ |
| 볼베어링 + 샤프트 | 정밀도 높음, 조립 복잡도 증가 | |
| 슬라이딩 베어링 | 단순하나 마찰 및 내구성 열위 | |

**User's choice:** Claude 판단 위임 → 터렛 베어링 채택

---

## 슬립링 포함 여부

| Option | Description | Selected |
|--------|-------------|----------|
| 슬립링 (4채널) | 전원+신호 안정 공급, 표준 해법 | ✓ |
| 무선 충전 | 배선 없음, 발열/공간 제약 | |
| 배선 고정 (회전 없이) | 전선 꼬임 발생 — 제외 | |

**User's choice:** Claude 판단 위임 → 슬립링 채택

---

## 제작 방식

| Option | Description | Selected |
|--------|-------------|----------|
| FDM 3D 프린팅 | 빠른 반복 설계, 초기 비용 낮음 | ✓ |
| CNC 가공 | 정밀도 높음, 비용/시간 큼 | |
| 기성품 케이스 활용 | 범용 한계, 커스텀 어려움 | |

**User's choice:** Claude 판단 위임 → 3D 프린팅 채택 (프레임/브래킷), 기성품 베어링·슬립링·모터 활용
