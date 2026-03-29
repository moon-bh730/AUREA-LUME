---
phase: 01-회전-메커니즘
plan: 01
type: execute
wave: 1
depends_on: []
files_modified:
  - .planning/phases/01-회전-메커니즘/BOM.md
  - hardware/cad/motor-mount-v1.step
  - hardware/cad/bearing-plate-v1.step
  - hardware/cad/base-assembly-v1.step
  - firmware/test/pwm_speed_test.ino
  - firmware/test/bench-test-results.md
autonomous: false
requirements: [REQ-회전]

must_haves:
  truths:
    - "모터가 360도 연속 회전하며 30분간 끊김이 없다"
    - "30cm 거리에서 측정한 소음이 55dB(A) 이하이다"
    - "PWM 3단계(저/중/고)에서 각각 구별 가능한 속도 차이가 난다"
    - "1kg 더미 하중을 올려도 회전이 안정적이다"
    - "슬립링을 통해 회전 중 전기 연속성이 유지된다"
  artifacts:
    - path: "hardware/cad/base-assembly-v1.step"
      provides: "전체 기구부 3D 모델 (모터+베어링+슬립링 동축 구조)"
    - path: "firmware/test/pwm_speed_test.ino"
      provides: "DRV8833 + ESP32 PWM 25kHz 검증용 스케치"
    - path: ".planning/phases/01-회전-메커니즘/BOM.md"
      provides: "부품 목록, 구매처, 조달 상태 추적"
  key_links:
    - from: "모터 샤프트"
      to: "슬립링 로터"
      via: "커플링 어댑터 (D형 4mm)"
      pattern: "동축 직결 — 편심 시 진동 발생"
    - from: "터렛 베어링 상판"
      to: "회전 상판"
      via: "볼트 체결"
      pattern: "수직 하중은 베어링이 담당, 모터는 토크만 제공"
    - from: "ESP32 GPIO (PWM 25kHz)"
      to: "DRV8833 AIN1"
      via: "3.3V 직결 (레벨 시프터 불필요)"
      pattern: "ledcSetup(ch, 25000, 8)"

user_setup:
  - service: 3D 프린터
    why: "모터 마운트, 베어링 플레이트, 베이스판 출력"
    dashboard_config:
      - task: "FDM 프린터 가용 여부 확인 (개인 보유 또는 출력 서비스)"
        location: "개인 장비 또는 3D 프린팅 서비스 업체"
  - service: 부품 구매
    why: "모터, 드라이버, 베어링, 슬립링 등 조달"
    env_vars: []
    dashboard_config:
      - task: "AliExpress 슬립링 선주문 (20일 리드타임)"
        location: "AliExpress — 검색어: capsule slip ring 4 wire 2A"
---

<objective>
저소음 360도 연속 회전이 가능한 기구부를 설계, 제작, 검증한다.

Purpose: 금동대향로 오브제가 전원만 연결하면 조용히 회전하는 핵심 메커니즘 완성.
이 기구부 위에 Phase 2(조명), Phase 3(발향) 모듈이 탑재되므로, 슬립링을 통한 전원 경로 확보가 필수.

Output:
- 조립 완료된 회전 기구부 프로토타입
- 4개 성공 기준 모두 통과한 검증 기록
- 3D CAD 파일 및 부품 목록(BOM)
</objective>

<execution_context>
@C:/Users/intra/claude cowork/.claude/get-shit-done/workflows/execute-plan.md
@C:/Users/intra/claude cowork/.claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/PROJECT.md
@.planning/ROADMAP.md
@.planning/STATE.md
@.planning/phases/01-회전-메커니즘/01-CONTEXT.md
@.planning/phases/01-회전-메커니즘/01-RESEARCH.md
@.planning/phases/01-회전-메커니즘/01-VALIDATION.md
</context>

<!-- ============================================================ -->
<!-- WAVE 0: 부품 조달 + 설계 준비                                   -->
<!-- 목적: 리드타임이 긴 부품을 먼저 주문하고, 설계 기준 문서를 확정한다  -->
<!-- ============================================================ -->

<tasks>

<task type="auto">
  <name>Task 0-1: BOM 확정 및 부품 주문</name>
  <id>T-0-1</id>
  <wave>0</wave>
  <files>.planning/phases/01-회전-메커니즘/BOM.md</files>
  <action>
아래 부품 목록을 BOM.md 파일로 작성한다.
각 부품에 대해 규격, 수량, 구매처, 예상 가격, 리드타임, 주문 상태를 기록한다.

**Core 부품 (per D-01, D-03, D-04, D-06, D-09):**

| 부품 | 규격 | 수량 | 구매처 | 예상 가격 | 리드타임 |
|------|------|------|--------|-----------|----------|
| DC 기어드모터 | JGA25-370 12V 5RPM 또는 10RPM | 1 | 모터뱅크/쿠팡 | 8,000~15,000원 | 1~3일 |
| 모터 드라이버 | DRV8833 모듈 | 1 | 디바이스마트/아이씨뱅큐 | 2,000~4,000원 | 1~3일 |
| 터렛 베어링 | 100mm 알루미늄 Lazy Susan | 1 | 쿠팡/네이버 | 5,000~12,000원 | 1~5일 |
| 슬립링 | 4채널 캡슐형 2A/채널, 내경 12~15mm | 1 | AliExpress (capsule slip ring 4 wire 2A) | $3~8 | **20일** |
| PETG 필라멘트 | 1.75mm, 1kg | 1 | 쿠팡/3D프린팅몰 | 25,000~40,000원 | 1~3일 |

**지원 부품:**

| 부품 | 규격 | 수량 | 구매처 | 예상 가격 | 비고 |
|------|------|------|--------|-----------|------|
| 커플링 어댑터 | D형 4mm 또는 5mm (모터 샤프트 규격 확인 후) | 1 | 모터뱅크/AliExpress | 1,000~3,000원 | 모터 샤프트 직경에 맞춰 선택 |
| DC 전원 어댑터 | 12V 2A 이상 | 1 | 쿠팡 | 5,000~10,000원 | 모터 정격전류 + 30% 여유 |
| 실리콘 진동 흡수 패드 | 3mm 두께, 50x50mm | 2 | 쿠팡/다이소 | 1,000~3,000원 | 모터 마운트 아래 부착 |
| M3 볼트+너트 세트 | M3x10, M3x15 각 10개 | 1 | 다이소/인터넷 | 2,000원 | 조립용 |
| Nyloc 잠금 너트 | M3 | 10개 | 인터넷 | 1,000원 | 진동 풀림 방지 (Research pitfall 방지) |

**주문 우선순위:**
1. 즉시 주문: 슬립링 (AliExpress, 20일 리드타임 — 크리티컬 패스)
2. 1일 이내: 모터, DRV8833, 베어링, 전원 어댑터 (국내, 1~3일)
3. 병행 주문: PETG 필라멘트, 볼트류, 진동 패드

**슬립링 주문 시 확인사항 (per Research Pitfall 3):**
- 제품 페이지에서 "through bore" 또는 "bore size" 명시 확인
- 내경이 모터 샤프트(4~5mm) 이상인지 확인
- 외경이 터렛 베어링 내경(~50mm)보다 작은지 확인
  </action>
  <verify>
BOM.md 파일이 존재하고, 모든 Core 부품 5종과 지원 부품 5종이 기록되어 있다.
각 부품에 규격, 수량, 구매처, 가격, 리드타임, 주문 상태 컬럼이 있다.
  </verify>
  <done>
BOM.md 작성 완료. 슬립링 AliExpress 주문 가능 상태.
모든 부품에 구매처와 규격이 명시되어 있다.
  </done>
  <success_criteria>SC-1, SC-2, SC-3, SC-4 (모든 기준의 사전 조건)</success_criteria>
</task>

<task type="checkpoint:human-action" gate="blocking">
  <name>Task 0-2: 부품 주문 실행</name>
  <id>T-0-2</id>
  <wave>0</wave>
  <action>
사용자가 BOM.md를 기준으로 실제 부품을 주문한다.
  </action>
  <how-to-verify>
1. AliExpress에서 슬립링 주문 완료 (주문번호 기록)
2. 국내 쇼핑몰에서 모터, DRV8833, 베어링, 전원 어댑터 주문 완료
3. PETG 필라멘트, 볼트류, 진동 패드 주문 완료
4. BOM.md에 각 부품 주문 상태를 "주문완료 (날짜)" 로 업데이트
  </how-to-verify>
  <resume-signal>"주문 완료" 입력 후 BOM.md 주문 상태 업데이트</resume-signal>
  <done>모든 Core 부품 5종 주문 완료, BOM.md 주문 상태 업데이트됨</done>
  <success_criteria>SC-1, SC-2, SC-3, SC-4 (사전 조건)</success_criteria>
</task>

<!-- ============================================================ -->
<!-- WAVE 1: 3D 모델 설계 + 전기 벤치 테스트 (병렬 가능)              -->
<!-- 목적: 슬립링 배송 대기 중에 설계와 전기 테스트를 병렬 진행         -->
<!-- 국내 부품(모터, DRV8833, 베어링) 도착 후 시작                    -->
<!-- ============================================================ -->

<task type="auto">
  <name>Task 1-1: 기구부 3D CAD 모델 설계</name>
  <id>T-1-1</id>
  <wave>1</wave>
  <depends_on>T-0-2 (국내 부품 도착 후 실측 치수 반영)</depends_on>
  <files>
hardware/cad/motor-mount-v1.step
hardware/cad/bearing-plate-v1.step
hardware/cad/top-plate-v1.step
hardware/cad/base-assembly-v1.step
hardware/cad/README.md
  </files>
  <action>
3D CAD 소프트웨어(Fusion 360, Onshape 등)로 기구부 전체 구조를 설계한다.

**설계 구조 (per Research Architecture Pattern — 동축 배치):**

```
[고정 베이스판]
  +-- 모터 마운트 (PETG) — 모터 세로 장착
  |     +-- JGA25-370 모터 (샤프트 위로 돌출)
  |           +-- 커플링 어댑터 (D형 샤프트 -> 원형 축)
  |                 +-- 슬립링 스테이터 연결
  +-- 슬립링 (4채널, 스테이터는 고정 베이스에 고정)
  |     +-- 로터는 회전 상판과 함께 회전
  +-- 터렛 베어링 100mm (아래 링=고정, 위 링=회전)
        +-- [회전 상판]
              +-- 오브제 거치대
              +-- 슬립링 로터 도선 -> Phase 2/3 모듈
```

**핵심 설계 원칙 (per D-04, D-05, Research):**
- 동축 정렬: 모터 샤프트, 슬립링 중심, 베어링 중심이 단일 수직축 (Research: 편심 시 진동 발생)
- 하중 분리: 수직 하중(오브제)은 터렛 베어링이 담당. 모터는 회전 토크만 제공 (per D-04, D-05)
- 열 이격: 모터 케이스와 PETG 마운트 사이 최소 2mm 공기 이격 (per Research Pitfall 4)

**각 파트 설계 상세:**

1. **motor-mount-v1 (모터 마운트)**
   - JGA25-370 모터 실측 외경에 맞춰 세로 장착 홀더
   - 모터 케이스와 PETG 사이 2mm 이격 (per Research Pitfall 4)
   - M3 볼트 체결홀 4개, 퍼리미터 4겹 이상 (per Research 3D 가이드)
   - 하면에 3mm 실리콘 패드 부착면 확보
   - 출력 설정: PETG, 인필 60~80% Gyroid, 레이어 0.2mm

2. **bearing-plate-v1 (베이스 고정판)**
   - 100mm 터렛 베어링 하부 링 고정용
   - 모터 마운트 결합 위치 포함
   - 슬립링 스테이터 고정 위치 포함
   - 베이스 직경: 베어링 외경 + 좌우 15mm 여유
   - 출력 설정: PETG, 인필 60% Gyroid, 레이어 0.2mm

3. **top-plate-v1 (회전 상판)**
   - 터렛 베어링 상부 링에 볼트 체결
   - 오브제 거치면 (직경 150mm 이내 가정)
   - 슬립링 로터 도선 경로용 케이블 홀
   - 출력 설정: PETG, 인필 40% Cross (진동 댐핑 최적화, per Research)

4. **base-assembly-v1 (전체 어셈블리)**
   - 위 3개 파트 + 모터 + 베어링 + 슬립링 조합 어셈블리
   - **반드시 단면도(section view)를 생성하여 동축 정렬 확인** (per Research Open Question 2)
   - 전체 높이, 모터 샤프트-슬립링-베어링 축 정렬 검증

**README.md:**
각 파일의 출력 방향, 인필 설정, 서포트 필요 여부 기록.
  </action>
  <verify>
- 4개 CAD 파일이 hardware/cad/ 디렉토리에 존재
- 어셈블리 단면도에서 모터 샤프트-슬립링-베어링 중심축이 일치
- 모터-PETG 간 2mm 이격이 단면도에서 확인 가능
- README.md에 각 파트 출력 설정이 기록됨
  </verify>
  <done>
전체 기구부 3D 모델 완성. 단면도에서 동축 정렬 확인됨.
각 파트의 3D 프린팅 설정이 README에 기록됨.
  </done>
  <success_criteria>SC-1(360도 회전 구조), SC-4(하중 지지 구조)</success_criteria>
</task>

<task type="auto">
  <name>Task 1-2: DRV8833 + 모터 전기 벤치 테스트</name>
  <id>T-1-2</id>
  <wave>1</wave>
  <depends_on>T-0-2 (모터, DRV8833 도착 후)</depends_on>
  <files>firmware/test/pwm_speed_test.ino</files>
  <action>
국내 부품(모터, DRV8833) 도착 후, 브레드보드에서 기본 전기 동작을 검증한다.
기구부 조립 전에 전기적 문제를 선별하여, 조립 후 디버깅 범위를 줄인다.

**배선 (per D-03, Research DRV8833 배선):**
```
ESP32 GPIO 18 (PWM) -> DRV8833 AIN1
ESP32 GPIO 19       -> DRV8833 AIN2 (LOW 고정, CW 방향)
ESP32 GPIO 5        -> DRV8833 nSLEEP (HIGH = 활성)
ESP32 GND           -> DRV8833 GND
DC 12V 어댑터 +     -> DRV8833 VM
DC 12V 어댑터 -     -> DRV8833 GND (공통 GND)
DRV8833 AOUT1/AOUT2 -> JGA25-370 모터 단자
```

**검증용 펌웨어 (pwm_speed_test.ino):**
- ESP32 LEDC PWM 25kHz 설정 (per Research Pitfall 1 — 5kHz 절대 사용 금지)
- 3단계 속도: duty 40 (저속), 100 (중속), 200 (고속) (per D-02)
- 각 단계 10초씩 순환, 사이에 2초 정지
- 시리얼 모니터에 현재 단계·듀티비 출력

**벤치 테스트 항목:**
1. 모터 기동 확인: 최저 듀티비(40)에서 정지 상태로부터 출발 가능한지 확인
   - 만약 기동 불가 시: 킥스타트 로직 필요 여부 기록 (Phase 5에서 구현)
2. 3단계 속도 차이 확인: 육안으로 저/중/고 구별 가능한지
3. 소음 측정: 스마트폰 앱으로 30cm 거리 dB 측정 (모터 단독, 기구부 없는 상태)
   - PWM 5kHz vs 25kHz 비교 측정 (Research 검증)
4. 모터 회전 방향 확인: CW/CCW 전환 가능 여부
5. DRV8833 발열: 5분 연속 구동 후 드라이버 모듈 표면 온도 (손 접촉 확인)

**기록:** 테스트 결과를 firmware/test/bench-test-results.md에 기록.
  </action>
  <verify>
- pwm_speed_test.ino가 ESP32에 업로드되어 모터가 3단계로 회전
- 소음 측정값이 기록됨 (PWM 25kHz 기준)
- bench-test-results.md에 5개 테스트 항목 결과 기록
  </verify>
  <done>
DRV8833 + JGA25-370 조합이 25kHz PWM에서 3단계 속도로 동작 확인.
모터 단독 소음 측정값 기록 완료.
기동 토크 이슈 유무 확인.
  </done>
  <success_criteria>SC-2(소음 사전 검증), SC-3(3단계 속도 사전 검증)</success_criteria>
</task>

<task type="checkpoint:human-verify" gate="blocking">
  <name>Task 1-3: Wave 1 검증 체크포인트</name>
  <id>T-1-3</id>
  <wave>1</wave>
  <depends_on>T-1-1, T-1-2</depends_on>
  <what-built>
1. 기구부 3D CAD 모델 (동축 구조, 4개 파트)
2. DRV8833 + 모터 전기 벤치 테스트 결과
  </what-built>
  <how-to-verify>
1. CAD 어셈블리 단면도를 열어 모터-슬립링-베어링 축이 일직선인지 확인
2. 모터-PETG 간 2mm 이격이 설계에 반영되었는지 확인
3. bench-test-results.md에서 소음 측정값이 55dB 이하인지 확인 (모터 단독)
4. 3단계 속도 차이가 명확히 구분되는지 확인
5. 기동 토크 이슈가 있다면 기록 확인
  </how-to-verify>
  <resume-signal>"Wave 1 승인" 또는 수정 사항 기술</resume-signal>
  <done>CAD 설계와 전기 테스트 모두 승인됨. Wave 2 진행 가능.</done>
</task>

<!-- ============================================================ -->
<!-- WAVE 2: 3D 프린팅 제작 + 기구부 조립                            -->
<!-- 목적: 설계된 파트를 출력하고 전체 기구부를 조립한다                -->
<!-- ============================================================ -->

<task type="checkpoint:human-action">
  <name>Task 2-0: 슬립링 수령 확인</name>
  <id>T-2-0</id>
  <wave>2</wave>
  <depends_on>T-0-2 (슬립링 주문 완료)</depends_on>
  <action>
AliExpress에서 주문한 슬립링(4채널, 2A/채널)이 실제로 수령되었는지 확인한다.

수령 후:
1. 외관 검사: 4채널 확인, 내경 φ12~15mm 확인
2. 통전 확인: 멀티미터로 4채널 각각 통전 여부 점검
3. 회전 확인: 로터가 부드럽게 회전하는지 수동 체크
4. BOM.md에 수령일 및 상태 기록
  </action>
  <how-to-verify>
슬립링이 손에 있고 4채널 통전 확인 완료.
  </how-to-verify>
  <resume-signal>슬립링 수령 확인, 통전 이상 없음</resume-signal>
  <done>슬립링 수령 및 기본 검사 완료. T-2-2 조립 진행 가능.</done>
</task>

<task type="auto">
  <name>Task 2-1: 3D 프린팅 출력</name>
  <id>T-2-1</id>
  <wave>2</wave>
  <depends_on>T-1-3 (Wave 1 승인 후)</depends_on>
  <files>hardware/printed-parts/print-log.md</files>
  <action>
CAD 파일을 STL로 내보내고 3D 프린터로 출력한다.

**출력 순서 (우선순위):**

1. **motor-mount-v1.stl**
   - 소재: PETG
   - 인필: 70% Gyroid
   - 퍼리미터: 4겹 (스크루홀 강도 확보, per Research)
   - 레이어: 0.2mm
   - 출력 방향: 모터 샤프트 방향(수직)으로 레이어 적층 (per Research: 체결력 방향과 레이어 평행)
   - 서포트: 내부 오버행 부분만 최소 적용
   - 예상 시간: 2~3시간

2. **bearing-plate-v1.stl**
   - 소재: PETG
   - 인필: 60% Gyroid
   - 레이어: 0.2mm
   - 출력 방향: 평면이 바닥 (Z축=두께 방향)
   - 서포트: 불필요 (예상)
   - 예상 시간: 3~4시간

3. **top-plate-v1.stl**
   - 소재: PETG
   - 인필: 40% Cross (진동 댐핑 최적화, per Research)
   - 레이어: 0.2mm
   - 출력 방향: 평면이 바닥
   - 서포트: 케이블 홀 부분만
   - 예상 시간: 2~3시간

**출력 후 확인:**
- 각 파트 치수를 캘리퍼스로 실측하여 CAD 대비 오차 0.3mm 이내 확인
- 스크루홀에 M3 볼트 시험 삽입 — 너무 빡빡하면 2.8mm 드릴로 확공
- 모터 마운트에 모터 시험 끼움 — 2mm 이격 확인

**print-log.md에 기록:**
각 파트의 실제 출력 시간, 소재 사용량, 치수 오차, 이슈 사항.
  </action>
  <verify>
- 3개 프린팅 파트가 출력 완료
- print-log.md에 각 파트 치수 실측값 기록
- 모터 마운트에 모터가 정상 장착 가능 (2mm 이격 확인)
  </verify>
  <done>
3개 PETG 파트 출력 완료. 치수 검증 통과. 모터 시험 장착 확인.
  </done>
  <success_criteria>SC-1(구조물 제작), SC-4(하중 지지 구조물)</success_criteria>
</task>

<task type="auto">
  <name>Task 2-2: 기구부 조립</name>
  <id>T-2-2</id>
  <wave>2</wave>
  <depends_on>T-2-1, T-2-0 (슬립링 수령 확인)</depends_on>
  <files>hardware/assembly/assembly-guide.md</files>
  <action>
모든 부품이 준비되면 기구부를 조립한다.

**조립 순서:**

**Step 1: 모터 마운트 조립**
- 모터 마운트 하면에 실리콘 진동 흡수 패드(3mm) 부착
- JGA25-370 모터를 모터 마운트에 세로 장착 (샤프트 위로 돌출)
- M3 Nyloc 너트로 고정 (진동 풀림 방지, per Research)
- 확인: 모터 케이스와 PETG 사이 2mm 이격 유지

**Step 2: 베이스 고정판 조립**
- 모터 마운트를 베이스 고정판(bearing-plate)에 볼트 체결
- 터렛 베어링 하부 링을 베이스 고정판에 볼트 체결
- 확인: 모터 샤프트 중심과 베어링 중심이 동축 (자 또는 캘리퍼스로 측정)

**Step 3: 슬립링 설치**
- 슬립링 스테이터(고정부)를 베이스 고정판에 고정
- 모터 샤프트와 슬립링 로터를 커플링 어댑터로 연결
- 확인: 슬립링이 모터와 동축, 자유 회전 시 걸림 없음

**Step 4: 회전 상판 조립**
- 회전 상판(top-plate)을 터렛 베어링 상부 링에 볼트 체결
- 슬립링 로터 도선을 회전 상판 케이블 홀로 통과
- 확인: 수동 회전 시 매끄럽게 360도 돌아감 (걸림/유격 없음)

**Step 5: 배선 연결**
- DRV8833 -> 모터 배선 연결 (브레드보드에서 검증 완료된 배선 그대로)
- 슬립링 스테이터측: 전원선(+5V/GND) 2채널 연결
- 슬립링 로터측: 회전 상판 위 테스트 LED 또는 멀티미터 프로브 연결
- 확인: 12V 전원 인가 시 모터 회전 + 슬립링 전기 연속성

**동축 정렬 최종 검증:**
- 저속 회전 상태에서 회전 상판 가장자리 편심 진동 확인
- 편심이 1mm 이상이면 베이스 고정판-모터 마운트 위치 재조정

**assembly-guide.md에 기록:**
각 Step 사진(선택), 동축 정렬 측정값, 발견된 이슈와 해결 방법.
  </action>
  <verify>
- 전체 기구부가 조립 완료
- 수동 회전 시 360도 매끄럽게 회전
- 전원 인가 시 모터 구동으로 회전
- 슬립링 통과 전기 연속성 확인 (멀티미터)
  </verify>
  <done>
기구부 조립 완료. 모터 구동 회전 + 슬립링 전기 연속성 확인.
동축 정렬 편심 1mm 이내.
  </done>
  <success_criteria>SC-1(360도 회전), SC-4(하중 지지 구조)</success_criteria>
</task>

<!-- ============================================================ -->
<!-- WAVE 3: 통합 검증                                              -->
<!-- 목적: 4개 성공 기준을 모두 정량적으로 검증한다                     -->
<!-- ============================================================ -->

<task type="auto">
  <name>Task 3-1: 전체 성공 기준 검증 테스트</name>
  <id>T-3-1</id>
  <wave>3</wave>
  <depends_on>T-2-2</depends_on>
  <files>hardware/test-results/phase1-verification.md</files>
  <action>
조립 완료된 기구부에 대해 4개 성공 기준 + 2개 추가 검증을 수행한다.

**Test 1: 360도 연속 회전 (SC-1, per REQ-회전-1)**
- 중속(duty 100)으로 30분 연속 구동
- 관찰: 회전 중단, 흔들림, 속도 불규칙 여부
- 합격: 30분 중 중단 0회, 속도 변동 +-20% 이내
- 기록: 시작 시간, 종료 시간, 관찰 메모

**Test 2: 소음 측정 (SC-2, per REQ-회전-2)**
- 스마트폰 소음 측정 앱(Decibel X 등) 사용
- 측정 조건: 주변 소음 40dB 이하 환경, 모터에서 30cm 거리
- 3단계 각각 1분 측정, 평균 dB 기록
- 합격: 30cm 거리 55dB(A) 이하
- 추가 기록: 1m 거리 측정값 (Phase 7 참고용)

**Test 3: 속도 3단계 확인 (SC-3, per REQ-회전-3)**
- 각 단계(duty 40/100/200)에서 1분씩 구동
- 스마트폰 슬로모션 촬영으로 실효 RPM 측정 (1회전 소요 시간 계측)
- 합격: 3단계 각각 구별 가능한 RPM 차이
- 기록: 각 단계 실효 RPM 값

**Test 4: 하중 지지 안정성 (SC-4, per REQ-회전-4)**
- 회전 상판에 1kg 더미 하중(물병 등) 탑재
- 중속에서 30분 연속 구동
- 합격: 하중 탑재 후 중단/기울어짐/변형 없음
- 확인: 베어링 유격, 마운트 변형 없음

**Test 5: 슬립링 전기 연속성 (추가, per REQ-회전-연결)**
- 회전 중 슬립링 전원 채널(+5V/GND)에 LED 연결
- 30분 회전 중 LED 깜빡임/소등 없음 확인
- 합격: 전기 단절 0회

**Test 6: 2시간 연속 내구 (추가, Phase 7 예비)**
- Test 1~5 통과 후, 저속에서 2시간 연속 구동
- 구동 후 모터 표면 온도 측정 (적외선 온도계 또는 손 접촉)
- PETG 마운트 변형 여부 육안 확인
- 합격: 2시간 무중단, 마운트 변형 없음

**phase1-verification.md에 기록:**
각 테스트 날짜, 조건, 측정값, 합격/불합격, 사진(선택).
  </action>
  <verify>
- phase1-verification.md에 6개 테스트 결과 모두 기록
- SC-1~SC-4 모든 항목 합격 판정
  </verify>
  <done>
4개 성공 기준 + 2개 추가 검증 모두 통과.
정량 측정값(dB, RPM, 시간, 온도)이 기록됨.
  </done>
  <success_criteria>SC-1, SC-2, SC-3, SC-4 (전체)</success_criteria>
</task>

<task type="checkpoint:human-verify" gate="blocking">
  <name>Task 3-2: Phase 1 최종 검증 체크포인트</name>
  <id>T-3-2</id>
  <wave>3</wave>
  <depends_on>T-3-1</depends_on>
  <what-built>
조립 완료된 저소음 360도 연속 회전 기구부 프로토타입.
DRV8833 + JGA25-370 모터 + 100mm 터렛 베어링 + 4채널 슬립링 통합 구조.
  </what-built>
  <how-to-verify>
1. phase1-verification.md를 열어 6개 테스트 결과 확인
2. 직접 기구부 동작 확인:
   - 전원 인가 -> 회전 시작 확인
   - 3단계 속도 전환 확인 (시리얼 모니터에서 단계 변경)
   - 귀로 소음 수준 체감 확인
   - 1kg 하중 올려 안정성 확인
   - 슬립링 통과 LED 점등 확인
3. 불합격 항목이 있으면 원인 분석 및 재작업 범위 결정
  </how-to-verify>
  <resume-signal>"Phase 1 합격" 또는 불합격 항목 및 재작업 지시</resume-signal>
  <done>
Phase 1 성공 기준 4개 모두 통과 확인.
Phase 2(조명 시스템) 진행 가능.
  </done>
</task>

</tasks>

<!-- ============================================================ -->
<!-- 검증 요약                                                      -->
<!-- ============================================================ -->

<verification>

## Wave별 검증 체크리스트

### Wave 0 완료 조건
- [ ] BOM.md 작성 완료
- [ ] 슬립링 AliExpress 주문 완료 (20일 리드타임)
- [ ] 국내 부품(모터, DRV8833, 베어링) 주문 완료

### Wave 1 완료 조건
- [ ] 기구부 3D CAD 4개 파트 + 어셈블리 완성
- [ ] 단면도에서 동축 정렬 확인
- [ ] 모터-PETG 간 2mm 이격 설계 확인
- [ ] DRV8833 + 모터 브레드보드 벤치 테스트 통과
- [ ] PWM 25kHz에서 3단계 속도 동작 확인
- [ ] 모터 단독 소음 55dB 이하 확인

### Wave 2 완료 조건
- [ ] PETG 파트 3개 출력 완료, 치수 검증
- [ ] 기구부 전체 조립 완료
- [ ] 동축 정렬 편심 1mm 이내
- [ ] 수동 + 모터 구동 360도 회전 확인
- [ ] 슬립링 전기 연속성 확인

### Wave 3 완료 조건 (Phase 1 성공 기준)
- [ ] SC-1: 30분 연속 360도 회전 끊김 없음
- [ ] SC-2: 30cm 거리 55dB(A) 이하
- [ ] SC-3: 3단계 속도 각각 구별 가능
- [ ] SC-4: 1kg 하중 30분 회전 안정
- [ ] 추가: 슬립링 전기 연속성 30분 무단절
- [ ] 추가: 2시간 연속 내구 테스트 통과

</verification>

<success_criteria>

## Phase 1 성공 기준 (from ROADMAP.md)

| ID | 기준 | 측정 방법 | 합격 조건 |
|----|------|-----------|-----------|
| SC-1 | 360도 연속 회전 | 30분 연속 구동 관찰 | 중단 0회 |
| SC-2 | 소음 허용 수준 이하 | 스마트폰 dB 앱, 30cm | 55dB(A) 이하 |
| SC-3 | 속도 3단계 조절 | 슬로모션 RPM 측정 | 3단계 각각 구별 가능 |
| SC-4 | 하중 안정 지지 | 1kg 하중 30분 구동 | 기울어짐/변형 없음 |

## 정량 기록 필수 항목

- 각 속도 단계 실효 RPM 값
- 각 속도 단계 소음 dB 값 (30cm, 1m)
- 2시간 내구 후 모터 표면 온도
- 동축 정렬 편심 측정값 (mm)

</success_criteria>

<output>
After completion, create `.planning/phases/01-회전-메커니즘/01-01-SUMMARY.md`
</output>

## PLAN COMPLETE
