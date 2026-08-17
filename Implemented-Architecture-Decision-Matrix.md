# 📐 구현된 아키텍처 의사결정 명세서 (Implemented Architecture Decision Matrix)

> **문서 표준**: 최상위 거버넌스 Google Antigravity Global AI System Standards  
> **저장소**: `ClarusIubar/shaving_him`  
> **대상 버전**: `v1.2.0-non-nullable-fail-fast`  
> **상태**: 승인 및 구현 완료 (Approved & Implemented)  

---

## 1. 개요 (Overview)

본 문서는 `shaving_him` 프로젝트 구축 및 리팩토링 과정에서 SOLID 원칙(SRP, OCP, LSP, ISP, DIP) 및 클린 아키텍처 표준에 따라 **어떤 아키텍처 패턴을 선택(Selected)하고 어떤 패턴을 배제(Rejected)했는지**, 그리고 각 계층별 책임 및 상호작용 통제 규칙을 명시한 정식 아키텍처 의사결정 명세서입니다.

---

## 2. 계층별 모듈 맵 및 책임 마트릭스 (Layered Module Map & Responsibility Matrix)

### 1) 계층 구조 맵 (Layer Map)

| 계층 (Layer) | 소유 및 관리 (Owns) | 소유하지 않음 (Does Not Own) | 허용 의존성 (May Depend On) |
| :--- | :--- | :--- | :--- |
| **Interface** | DOM 렌더링, Canvas 셀 그리기, 서브뷰 조율(`HUD`), 파티클 시각 FX(`ParticleSystem`), 사용자 입력(`BrushController`) | 도메인 상태 및 게임 승패 판단 | Application Layer DTOs |
| **Application** | 1-Photo 파이프라인 제어(`StagePipeline`), 소스 전략 핸들러(`StageSourceRegistry`), 세션 타이머 | 브라우저 캔버스/이미지 변환 세부 | Core Domain, Ports |
| **Core Domain** | 털 비트맵 행렬 연산(`HairGrid`), 점수/콤보 규칙(`ScoreCalculator`), Bresenham 보간(`LineRasterizer`), 스키마 검증(`SchemaValidator`), 세션 상태 머신 | 브라우저 DOM, Canvas API, 외부 툴 | Pure Value Objects, Domain DTOs |
| **Port** | 이미지 처리, 털 차이 계산, 아스키 변환, 스테이지 소스 추상 계약 | 외부 어댑터 구체 구현체 | Core / Application Types |
| **Adapter** | Canvas 2D 이미지 분석, 피부 톤 계산, 털 영역 좌표 추출(plain DTO 반환), JSON 스테이지 로더 | 도메인 게임 규칙 판단 | Ports, Browser Canvas APIs |

### 2) 모듈 세부 책임 마트릭스 (Module Responsibility Matrix)

| 모듈 (Module) | 소유 기능 (Owns) | 제외 기능 (Does Not Own) | 허용 의존 모듈 (May Talk To) | 금지 의존 모듈 (Must Not Talk To) |
| :--- | :--- | :--- | :--- | :--- |
| `HairGrid` | 1D `Uint8Array` 털 데이터, 국소 shaving | 브라우저 렌더링, HUD 점수 | 순수 수치 계산 | DOM, Canvas, Adapters |
| `ShaveSession` | 게임 상태 머신 (INIT/RUNNING/WON/TIMEOUT) | DOM 이벤트 처리 | `HairGrid`, `ScoreCalculator`, `GamePolicy` | Browser APIs, UI Components |
| `GameOrchestrator` | 게임 루프 타이머, 세션 디스패치 | 직접 Canvas 드로잉 | `ShaveSession`, `StagePipeline` | Canvas 2D Context |
| `StagePipeline` | OCP 기반 스테이지 로딩 조율, 런타임 스키마 가드 | 세부 소스 변환 로직 | `StageSourceRegistry`, `SchemaValidator` | Concrete Adapter Internals |
| `CanvasRenderer` | ASCII 셀 및 백그라운드 2D Redraw | 파티클 물리 연산(위임), 게임 승패 판정 | `ParticleSystem`, `GridGeometry` | Core Domain 직접 변개 |
| `ParticleSystem` | 털 파티클 물리 연산, 수명 감쇠, 자율 rAF 루프 | ASCII 캐릭터 그리드 렌더링 | Canvas Context | Domain Session State |
| `HUD (Facade)` | 4개 서브뷰 조율 및 통합 인터페이스 제공 | 개별 뷰 세부 DOM 파싱/이벤트 바인딩 | `StatsHUDView`, `StageSelectModalView`, `LoadingOverlayView`, `GameOverOverlayView` | Core Domain State Mutation |
| `LineRasterizer` | 2D 이산 Bresenham 라인 좌표 보간 순수 함수 | 마우스/터치 이벤트 제어 | 순수 수치 좌표 | Browser Event Objects |
| `SchemaValidator` | `StageDataDTO` 런타임 스키마 규격 검증 | 스테이지 데이터 변환/가공 | Domain DTO Types | Adapters / Browser DOM |

---

## 3. 패턴 선택 & 배제 의사결정 마트릭스 (Pattern Selection & Rejection Decision Matrix)

| 상황 / 요구사항 (Situation) | 선택된 패턴 (Selected Pattern) | **선택 사유 (Prefer Reason)** | 배제/미선택 패턴 (Rejected Pattern) | **배제 사유 (Avoid Reason)** |
| :--- | :--- | :--- | :--- | :--- |
| **외부 브라우저 Canvas 및 이미지 변환 격리** | **Ports & Adapters (Hexagonal)** | Canvas 2D / ImageData API 변경에도 핵심 도메인을 100% 독립 유지하기 위함 | **Direct DOM/Canvas Binding** | 도메인 코드가 브라우저 API와 강하게 결합되어 독립 단위 테스트가 불가능해짐 |
| **유즈케이스 단일 제어 창구 수록** | **Facade (`GameOrchestrator`)** | UI 계층이 복잡한 서브 시스템을 개별 조작하지 않고 단일 엔트리포인트를 사용함 | **Direct Multi-Module Calls** | UI가 도메인 객체를 무단 조작하여 권한 및 상태 검증이 우회될 위험 존재 |
| **다양한 스테이지 소스 변환 확장** | **Strategy Registry (`StageSourceRegistry`)** | 새로운 스테이지 포맷 추가 시 기존 파이프라인 수정 없이 핸들러만 등록(OCP 준수) | **Hardcoded If-Else Branching** | 소스 타입이 늘어날 때마다 `StagePipeline` 본체를 수정해야 하여 회귀 위험 발생 |
| **DiffEngine 데이터 계약 전달** | **Plain DTO (`{ hairPositions, skinBaseColors }`)** | 명시적 속성을 가진 순수 객체로 데이터 전달 규격을 표준화함 | **Array Monkey Patching (`array.prop = val`)** | 배열 인스턴스에 임의 프로퍼티를 부착하여 숨겨진 결합도와 직렬화 파손 유발 |
| **비대해진 HUD 뷰 관리** | **Decomposed Subviews + Aggregate Facade** | 4개 영역(스탯, 모달, 로딩, 오버레이)을 단일 책임 뷰로 분리하고 Facade로 하위 호환 유지 | **God Monolith View Class** | 단일 클래스 내 수많은 DOM 참조와 메서드가 뒤엉켜 유지보수와 단위 테스트 난항 |
| **털 파티클 시각 효과** | **Dedicated `ParticleSystem` Component** | 파티클 생성/감쇠/렌더링 생명주기를 캔버스 메인 드로잉과 분리하여 관리 | **Renderer Embedded State Loop** | `CanvasRenderer`가 ASCII 렌더링 외에 파티클 물리까지 담당하여 비대해짐 |
| **마우스/터치 드래그 보간** | **Pure Function (`LineRasterizer`)** | 브라우저 이벤트와 무관하게 2D 이산 선 보간을 순수 수학 함수로 격리 | **Embedded Brush Controller Logic** | 포인터 이벤트 핸들링과 알고리즘이 결합되어 알고리즘만 독립 테스트 불가 |
| **경계 데이터 무결성 보장** | **Runtime `SchemaValidator`** | 파이프라인 경계에서 필수 규격을 선제 검증하여 도메인 크래시를 원천 방지 | **Implicit Duck Typing / Silent Fallback** | 잘못된 데이터가 유입되어도 침묵하고 `NaN`이나 렌더링 깨짐 유발 |
| **테스트 가상 환경 격리** | **Unified Harness (`dom-mock-harness.js`)** | 표준화된 DOM/Window/Audio 픽스처 팩토리로 모든 테스트의 셋업을 일관되게 단일화 | **Piecemeal Inline Mocking** | 파일마다 제각각 작성된 불완전한 Mock으로 인해 중복 발생 및 테스트 취약 |
| **인터페이스 & 내부 데이터 신뢰성** | **Fail-Fast Boundary & Non-Nullable Invariant** | 진입 경계(`doc`, `canvas`, DTO)에서 즉시 실패하고 내부는 Non-Nullable 보장하여 불필요한 분기 제거 | **Defensive Phantom Null Checking (`|| {}`, `if (el)`)** | 누락된 의존성을 가짜 기본값으로 덮어 Silent Failure 및 도메인 데이터 왜곡 유발 |

---

## 4. 컴포넌트 상호작용 허용/금지 마트릭스 (Component Interference Matrix)

| 호출 주체 (From) | 대상 모듈 (To) | 허용 여부 (Status) | 거버넌스 사유 (Governance Rationale) |
| :--- | :--- | :---: | :--- |
| `src/domain/*` | `src/adapters/*` | **금지 (Forbidden)** | 도메인 로직은 브라우저 Canvas API 없이 Node.js에서 100% 독립 테스트 가능해야 함 |
| `src/domain/*` | `window / document` | **금지 (Forbidden)** | 도메인은 순수 자바스크립트 규칙이어야 함 |
| `src/ui/*` | `Core State Mutation` | **금지 (Forbidden)** | UI는 Orchestrator를 통해서만 단방향 명령어 전달 |
| `src/app/*` | `src/ports/*` | **허용 (Allowed)** | Orchestrator/Pipeline은 구현체가 아닌 추상 포트계약(Port)에만 의존함 |
| `src/adapters/*` | `HTMLCanvasElement` | **허용 (Allowed)** | 어댑터가 브라우저 이미지 분석 및 Canvas 조작을 전담함 |
