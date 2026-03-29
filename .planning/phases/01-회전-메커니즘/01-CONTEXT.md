# Phase 1: 회전 메커니즘 - Context

**Gathered:** 2026-03-29
**Status:** Ready for planning

<domain>
## Phase Boundary

저소음 360도 연속 회전이 가능한 기구부 설계 완성.
모터 선택, 회전 지지 구조, 슬립링 배치, 제작 방식을 결정하고 검증 기준을 수립한다.
LED 조명·발향 모듈의 전원 공급 경로도 이 페이즈에서 구조적으로 확보한다.

</domain>

<decisions>
## Implementation Decisions

### 모터 방식
- **D-01:** DC 기어드모터 + PWM 속도 제어 채택. 저속 연속 회전에서 스텝모터 대비 소음이 낮고 제어가 단순하다.
- **D-02:** 속도 단계는 최소 3단계 (저속/중속/고속) PWM 듀티비로 구현. 정밀 피드백 불필요.
- **D-03:** 모터 드라이버는 L298N 계열 또는 DRV8833 모듈 활용. ESP32 GPIO에서 직접 구동 금지.

### 회전 지지 구조
- **D-04:** 터렛 베어링(Lazy Susan Bearing) 채택. 오브제를 위에서 수직 하중으로 지지하면서 자유 회전 가능. 볼베어링+샤프트 대비 조립이 간단하고 하중 분산에 유리.
- **D-05:** 오브제 예상 하중 기준 500g~1kg으로 설계. 모터 토크 여유율 2배 이상 확보.

### 슬립링 구성
- **D-06:** 4채널 슬립링(내경 φ12~15mm) 필수 탑재. 회전체에 LED(Phase 2)·발향 모듈(Phase 3) 전원을 안정적으로 공급하기 위한 핵심 구조. 무선 충전 방식은 발열 및 공간 제약으로 제외.
- **D-07:** 채널 배분 기준(가이드): 2채널 전원(+5V/GND 또는 +12V/GND), 2채널 신호(추후 Phase 4에서 확정). 실제 전류 용량은 LED·발향 모듈 소비전력 확정 후 Phase 4에서 최종 검토.

### 제작 방식
- **D-08:** 프레임·브래킷류는 FDM 3D 프린팅으로 제작(PLA 또는 PETG). 빠른 반복 설계 가능.
- **D-09:** 베어링, 슬립링, 모터, 샤프트류는 기성품 구매. 직접 가공 없음.
- **D-10:** 최종 완성품 외장은 Phase 7(통합 조립)에서 별도 결정 — 이 페이즈는 기구부 기능 검증에 집중.

### Claude's Discretion
- 모터 RPM 기어비, 터렛 베어링 직경(100~150mm 범위 내): 오브제 크기 확정 전까지 플래너가 표준 규격 기준으로 결정.
- 3D 프린팅 레이어 방향, 인필율 등 출력 파라미터: 플래너/실행 단계에서 결정.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

No external specs — requirements fully captured in decisions above.

프로젝트 기준 문서:
- `.planning/PROJECT.md` — 프로젝트 전체 목표, 제약 조건(ESP32 기 승인, 배터리 없음, HA 로컬 연동)
- `.planning/ROADMAP.md` — Phase 1 성공 기준: 360도 연속 회전, 소음 허용 이하, 속도 3단계, 하중 지지

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- 없음 — 하드웨어 기구부 페이즈, 소프트웨어 자산 없음.

### Established Patterns
- 없음 — 첫 번째 페이즈.

### Integration Points
- **슬립링 채널 배분**은 Phase 2(조명), Phase 3(발향) 전원 요구사항 확정 후 재확인 필요.
- **모터 드라이버 핀맵**은 Phase 4(PCB 설계)에서 ESP32 GPIO 배정과 함께 확정.

</code_context>

<specifics>
## Specific Ideas

- 오브제 원형: 국보 제287호 백제 금동대향로 — 회전 시 조명과 어우러지는 시각적 완성도가 핵심.
- "전원 연결만으로 작동"이 UX 원칙 — 회전 메커니즘도 전원 인가 즉시 기본 동작해야 함 (펌웨어 Phase 5에서 구현, 기구부는 그에 맞게 항시 준비 상태).

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 01-회전-메커니즘*
*Context gathered: 2026-03-29*
