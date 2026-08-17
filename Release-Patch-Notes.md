# 📋 릴리스 패치노트 (Release Patch Notes)

> **프로젝트**: `shaving_him`  
> **웹 애플리케이션**: [https://clarusiubar.github.io/shaving_him/](https://clarusiubar.github.io/shaving_him/)  
> **최신 버전**: `v1.2.0-non-nullable-fail-fast` (2026-08-17)  

---

## 🚀 버전별 패치노트 요약 (Version History)

- **[v1.2.0-non-nullable-fail-fast](#v120-non-nullable-fail-fast-2026-08-17)**: 엄격 Non-Nullable 불변식 정합, 4대 UI 서브뷰 및 HUD Facade 생성자 Fail-Fast 보장, 어댑터 기본 파라미터 은폐 제거, 도메인 불변식 확립 및 브랜치 커버리지 95.63% 달성
- **[v1.1.0-architecture-quality](#v110-architecture-quality-2026-08-15)**: 아키텍처 정규화(DTO/LSP/스키마 가드), UI 계층 SRP 분할(HUD 서브뷰/파티클 시스템/래스터라이저), 공통 Mock 하네스 및 도메인 단위 테스트 스위트 전면 통합
- **[v1.0.8-cleanup](#v108-cleanup-2026-08-06)**: HUD 필드 표시 결함 정합, GitHub Actions CI 품질 게이트 자동화 및 패키지 표준화
- **[v1.0.7-boundaries](#v107-boundaries-2026-08-05)**: GridGeometry 값 객체 도입, High-DPI 브러시 좌표 정합, 소스 핸들러 OCP 레지스트리 구축
- **[v1.0.5-quality](#v105-quality-2026-08-05)**: ES 모듈 readyState 바인딩, 4단계 실시간 프로그레스 UI, 엄격 RGR TDD 가버넌스 및 라인/함수 100% (브랜치 91.32%) 커버리지 증명
- **[v1.0.4-enhanced](#v104-enhanced-2026-08-05)**: Web Audio API 사운드 이펙트(면도음, 콤보음, 승리 펜파레), 모바일 터치 궤적 보간, 털 흩날림 파티클 FX 및 PNG 저장
- **[v1.0.3-enhanced](#v103-enhanced-2026-08-04)**: 키보드 단축키 UX, 콤보 디스플레이, High-DPI 렌더링 및 이미지 로드 에러 예외 가드
- **[v1.0.2-enhanced](#v102-enhanced-2026-08-01)**: UX 브러시 휠 동기화, PNG/WEBP 알파 채널 가드, 캔버스 fillStyle 렌더링 최적화, 게임 세션 상태 얼리 리턴 가드
- **[v1.0.1-refactored](#v101-refactored-2026-07-30)**: 게임 리스타트 털 복원, ObjectURL 메모리 누수 방지, Port-Adapter 시그니처 표준화, 동적 피부 톤 추출
- **[v1.0.0-modular](#v100-modular-2026-07-27)**: 모놀리식 코드 5계층 클린 아키텍처 리팩토링 및 브라우저 실시간 1-Photo 파이프라인 탑재

---

## 💎 v1.2.0-non-nullable-fail-fast (2026-08-17)

### 📌 개요
v1.2.0 라운드에서는 내부 계층에 산재하던 무의미한 방어적 Nullable 기본값(`|| {}`, `|| 0`, `if (el)`) 및 은폐형 기본 파라미터를 전면 제거하고, 계층 경계에서 즉시 실패(`Fail-Fast`)하도록 표준화하여 **라인 100%, 함수 100%, 브랜치 95.63%** 품질 게이트를 달성했습니다.

### 🛠️ 세부 변경 내역

| 구분 | 관련 이슈 | 버그 원인 및 이슈 내용 | 구현된 해결책 (Solution) | PR & 검증 |
| :--- | :---: | :--- | :--- | :---: |
| **UI Fail-Fast** | **[#106](https://github.com/ClarusIubar/shaving_him/issues/106)** | 서브뷰 생성자에서 `doc` 인자 누락 시 조용히 깨진 상태 유지, `snapshot \|\| {}` 등 유령 fallback 산재 | 모든 서브뷰 및 HUD에 Fail-Fast 생성자(`if (!doc) throw...`) 도입 및 Non-Nullable DTO 직결 바인딩 (4개 서브뷰 100% 브랜치 달성) | [PR #109](https://github.com/ClarusIubar/shaving_him/pull/109) |
| **어댑터 정합** | **[#107](https://github.com/ClarusIubar/shaving_him/issues/107)** | `CanvasAsciiConverterAdapter`의 기본 파라미터(`= 280, = 219`)가 인자 누락을 은폐하고 `StaticJsonStageAdapter`에 복잡한 다중 단락 평가 중첩 | 필수 파라미터 명시화, 차원 검증 에러 명확화, 정적 스테이지 fallback 로직 선형화 (어댑터 100% 브랜치 달성) | [PR #110](https://github.com/ClarusIubar/shaving_him/pull/110) |
| **도메인/앱 정합** | **[#108](https://github.com/ClarusIubar/shaving_him/issues/108)** | `GridGeometry`, `GameOrchestrator`, `CanvasRenderer` 내부의 불필요한 삼항 연산 및 null 방어 분기 잔재 | 도메인 불변식 정합, 렌더러 파티클 시스템 체크 간소화, `grid-geometry.js` 및 `stage-source-handlers.js` 100% 브랜치 달성 | [PR #111](https://github.com/ClarusIubar/shaving_him/pull/111) |

> **Parent Milestone**:
> - [#105](https://github.com/ClarusIubar/shaving_him/issues/105) `[TSK-012-00] 엄격 Non-Nullable & Fail-Fast 표준 적용을 통한 무의미 분기 제거 및 100% 브랜치 커버리지 달성` (CLOSED)

---

## 💎 v1.1.0-architecture-quality (2026-08-15)

### 📌 개요
v1.1.0 라운드에서는 아키텍처 정규화(`TSK-009`), UI 계층 SRP 분할(`TSK-010`), 테스트 품질 고도화(`TSK-011`)의 3개 대형 마일스톤(총 9개 서브태스크)을 Strict RGR TDD와 Worktree 격리 PR 방식으로 완벽하게 수행했습니다.

### 🛠️ 세부 변경 내역

| 구분 | 관련 이슈 | 버그 원인 및 이슈 내용 | 구현된 해결책 (Solution) | PR & 검증 |
| :--- | :---: | :--- | :--- | :---: |
| **DTO 규격화** | **[#86](https://github.com/ClarusIubar/shaving_him/issues/86)** | `DeltaDiffEngineAdapter`가 반환 배열에 `skinBaseColors` 프로퍼티를 몽키패치하여 숨김 | 명시적 plain DTO (`{ hairPositions, skinBaseColors }`) 반환 규격으로 전면 개편 | [PR #97](https://github.com/ClarusIubar/shaving_him/pull/97) |
| **LSP 정합** | **[#87](https://github.com/ClarusIubar/shaving_him/issues/87)** | `DiffEnginePort` 인터페이스와 어댑터 간 파라미터 시그니처(`skinLumThreshold`) 불일치 | 포트 추상 시그니처 갱신 및 LSP 다형성 적합 계약 테스트 스위트 구축 | [PR #97](https://github.com/ClarusIubar/shaving_him/pull/97) |
| **스키마 가드** | **[#88](https://github.com/ClarusIubar/shaving_him/issues/88)** | 파이프라인 경계에서 비정상 `StageDataDTO` 객체 유입 시 런타임 오류 위험 | `src/domain/schema-validator.js` 런타임 스키마 검증기 구현 및 파이프라인 가드 | [PR #97](https://github.com/ClarusIubar/shaving_him/pull/97) |
| **알고리즘 분리** | **[#92](https://github.com/ClarusIubar/shaving_him/issues/92)** | `BrushController` 내부에 Bresenham 2D 래스터라이징 알고리즘이 강결합 | `src/domain/line-rasterizer.js` 독립 순수 함수 유틸리티로 추출 | [PR #98](https://github.com/ClarusIubar/shaving_him/pull/98) |
| **파티클 분리** | **[#91](https://github.com/ClarusIubar/shaving_him/issues/91)** | `CanvasRenderer`가 ASCII 렌더링 외에 파티클 물리 연산/애니메이션 루프까지 비대하게 담당 | `src/ui/particle-system.js` 독립 엔진으로 분리 및 `CanvasRenderer`에 합성 | [PR #99](https://github.com/ClarusIubar/shaving_him/pull/99) |
| **HUD 분할** | **[#90](https://github.com/ClarusIubar/shaving_him/issues/90)** | `HUD` 모놀리스 클래스가 5개 이상의 개별 UI 영역을 혼자 관리하여 SRP 위반 | 4개 서브뷰(`StatsHUDView`, `StageSelectModalView`, `LoadingOverlayView`, `GameOverOverlayView`)로 분해 및 하위 호환 Facade 재구성 | [PR #100](https://github.com/ClarusIubar/shaving_him/pull/100) |
| **Mock 단일화** | **[#95](https://github.com/ClarusIubar/shaving_him/issues/95)** | 테스트 파일마다 DOM, Window, AudioContext 인라인 Mock이 산발되어 유지보수 저해 | `tests/helpers/dom-mock-harness.js` 표준 가상 Mock 하네스 팩토리 구축 | [PR #101](https://github.com/ClarusIubar/shaving_him/pull/101) |
| **경계값 검증** | **[#96](https://github.com/ClarusIubar/shaving_him/issues/96)** | `ScoreCalculator` 및 `HairGrid`의 극단 경계값(음수/대규모 1,000x1,000 그리드) 방어 테스트 부재 | `tests/domain/boundary-mutation.test.js` 경계값, 돌연变이 및 성능 스트레스 테스트 보강 | [PR #102](https://github.com/ClarusIubar/shaving_him/pull/102) |
| **테스트 통합** | **[#94](https://github.com/ClarusIubar/shaving_him/issues/94)** | `tests/app/` 아래 브랜치 커버리지 땜질용으로 생성된 18개 이상의 파편화 테스트 파일 산재 | 도메인/유스케이스 단위(`tests/app/`, `tests/ui/`) 모듈별 클린 테스트 스위트로 전면 통합 정리 | [PR #103](https://github.com/ClarusIubar/shaving_him/pull/103) |

> **Parent Milestones**:
> - [#85](https://github.com/ClarusIubar/shaving_him/issues/85) `[TSK-009-00] 아키텍처 정규화: DiffEngine DTO 계약 표준화, 스키마 가드 및 포트-어댑터 LSP 정합` (CLOSED)
> - [#89](https://github.com/ClarusIubar/shaving_him/issues/89) `[TSK-010-00] UI/Interface 계층 단일 책임 원칙(SRP) 기반 컴포넌트 분할 및 파티클 엔진 모듈화` (CLOSED)
> - [#93](https://github.com/ClarusIubar/shaving_him/issues/93) `[TSK-011-00] 테스트 품질 고도화: 파편화 테스트 스위트 통합 및 공통 DOM/Audio Mock Harness 구축` (CLOSED)

---

## 💎 v1.0.8-cleanup (2026-08-06)

### 📌 개요
HUD 표시 결함 정합, GitHub Actions CI 자동화 파이프라인 도입, package.json 표준화 및 잔여 데드코드 정리를 완료했습니다.

> **Parent Issue**: [#44](https://github.com/ClarusIubar/shaving_him/issues/44) `[TSK-008-00] HUD 표시 결함 정합, CI 품질 게이트 자동화 및 저장소/렌더링 잔여 정리` (CLOSED)

---

## 💎 v1.0.7-boundaries (2026-08-05)

### 📌 개요
`GridGeometry` 값 객체 도입으로 High-DPI 레티나 디스플레이 브러시 좌표 변환 결함을 해결하고, 소스 핸들러 OCP 레지스트리를 구축하여 확장성을 확보했습니다.

> **Parent Issue**: [#34](https://github.com/ClarusIubar/shaving_him/issues/34) `[TSK-007-00] v1.0.6 코드 리뷰 기반 정합성 결함 수정, 그리드 기하 통합 및 포트/어댑터 경계 강화` (CLOSED)

---

## 💎 v1.0.5-quality (2026-08-05)

### 📌 개요
ES 모듈 부트스트랩 시점 버그 전면 해결, 4단계 실시간 사진 변환 프로그레스 바 UI 구축, 엄격한 Red-Green-Refactor (RGR) TDD 가버넌스 전역 등록.
