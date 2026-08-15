# 🏛️ 아키텍처 명세서 (Architecture Specification): `shaving_him`

> **문서 상태**: 승인된 아키텍처 명세서 (Approved Architecture Specification)  
> **거버넌스 권한**: Google Antigravity Global AI System Standards  
> **저장소**: `ClarusIubar/shaving_him`  
> **대상 버전**: `v1.1.0-architecture-quality`  

---

## 1. 개요 및 시스템 목표 (Overview & System Goals)

`shaving_him`은 사용자가 캔버스 위의 캐릭터 털을 면도날 커서로 마우스/터치 드래그하여 제거하고 점수를 획득하는 웹 기반 실시간 면도 게임입니다.

### 문제 정의 (Problem Statement)
과거 단일 모놀리식 스크립트 기반 구현 방식은 정적 대용량 사전 계산 데이터(`game_data.json`, 1.8MB)에 의존하고, 거대한 `HUD` 및 `CanvasRenderer` 모놀리스 클래스에 UI, 물리 연산, 알고리즘이 결합되어 확장과 단위 테스트가 불가능했습니다.

### 시스템 목표 (System Objectives)
1. **1-Photo 브라우저 실시간 파이프라인**: 털 사진 1장을 입력받아 동적 피부 톤 추출, 털 영역 디프(Diff), 아스키(ASCII) 아트 스테이지를 브라우저 내에서 실시간(1초 이내) 생성합니다.
2. **순수 5계층 클린 아키텍처 & DIP/LSP 준수**: 게임 도메인 로직과 브라우저 DOM/Canvas API 간 결합도를 0%로 유지하고, OCP 전략 핸들러(`StageSourceRegistry`)를 통해 유연한 확장을 지원합니다.
3. **SRP 기반 컴포넌트 분할**: `HUD`는 단일 책임을 가진 4개 서브뷰(`StatsHUDView`, `StageSelectModalView`, `LoadingOverlayView`, `GameOverOverlayView`)를 조율하는 파사드로 동작하며, `ParticleSystem` 및 `LineRasterizer`가 독립 모듈로 물리/연산 책임을 전담합니다.
4. **런타임 스키마 가드 & 엄격 불변 계약**: `validateStageData(stageData)`를 통해 파이프라인 및 도메인 진입점의 부적격 DTO 침투를 원천 차단합니다.

---

## 2. 계층별 모듈 맵 및 역할 정의 (Layered Module Map & Responsibilities)

```mermaid
flowchart TD
  subgraph Interface Layer [src/ui]
    Renderer["CanvasRenderer"]
    Particles["ParticleSystem"]
    Brush["BrushController"]
    Audio["SoundEffects"]
    HUD["HUD (Facade)"]
    subgraph Views [src/ui/views]
      Stats["StatsHUDView"]
      Modal["StageSelectModalView"]
      Loading["LoadingOverlayView"]
      Over["GameOverOverlayView"]
    end
  end

  subgraph Application Layer [src/app]
    Orchestrator["GameOrchestrator"]
    Pipeline["StagePipeline"]
    Registry["StageSourceRegistry"]
    CompRoot["CompositionRoot"]
  end

  subgraph Core Domain Layer [src/domain]
    Session["ShaveSession"]
    Grid["HairGrid"]
    Score["ScoreCalculator"]
    Policy["GamePolicy"]
    Geom["GridGeometry"]
    Raster["LineRasterizer"]
    Schema["SchemaValidator"]
  end

  subgraph Port Contracts [src/ports]
    ImgPort["ImageProcessorPort"]
    AsciiPort["AsciiConverterPort"]
    DiffPort["DiffEnginePort"]
    SourcePort["StageSourcePort"]
  end

  subgraph Adapters [src/adapters]
    ImgAdap["CanvasImageProcessorAdapter"]
    AsciiAdap["CanvasAsciiConverterAdapter"]
    DiffAdap["DeltaDiffEngineAdapter"]
    JsonAdap["StaticJsonStageAdapter"]
  end

  HUD --> Stats
  HUD --> Modal
  HUD --> Loading
  HUD --> Over
  Renderer --> Particles
  Brush --> Raster
  Orchestrator --> Session
  Session --> Grid
  Session --> Score
  Session --> Policy
  Pipeline --> Registry
  Pipeline --> Schema
  Registry --> ImgPort
  Registry --> AsciiPort
  Registry --> DiffPort
  Registry --> SourcePort
  ImgAdap -. implements .-> ImgPort
  AsciiAdap -. implements .-> AsciiPort
  DiffAdap -. implements .-> DiffPort
  JsonAdap -. implements .-> SourcePort
```

### 계층별 역할 정의 마트릭스 (Layer Responsibility Matrix)

| 계층 (Layer) | 경로 (Path) | 주요 역할 및 책임 (Responsibilities) | 허용 의존성 | 금지 의존성 |
| --- | --- | --- | --- | --- |
| **Interface** | `src/ui/` | DOM 렌더링, 캔버스 2D Redraw, 파티클 물리 연산(`ParticleSystem`), 서브뷰 조율(`HUD`), 터치/마우스 제어 | Application Layer DTOs | Core Domain 직접 변개, Adapters 내부 |
| **Application** | `src/app/` | 게임 루프 타이머 디스패치, 스테이지 소스 전략 조율(`StagePipeline`, `StageSourceRegistry`), 컴포지션 루트 | Core Domain, Ports | Adapter 구현체 내부, 직접 DOM 조작 |
| **Core Domain** | `src/domain/` | 털 2D 비트맵(`HairGrid`), 점수/콤보 수식(`ScoreCalculator`), Bresenham 보간(`LineRasterizer`), 스키마 검증(`SchemaValidator`), 세션 상태 머신 | Pure Value Objects | Browser DOM, Canvas APIs, Adapters |
| **Port** | `src/ports/` | 이미지 처리, 털 차이 계산, 아스키 아트 변환, 스테이지 소스 추상 인터페이스 정의 | Domain & App DTOs | Concrete Adapter 구현체 |
| **Adapter** | `src/adapters/` | Canvas 2D 이미지 분석, 피부 톤 평탄화, 털 영역 좌표 추출(plain DTO 반환), JSON 스테이지 로더 | Ports, Browser APIs | Core Domain 직접 상태 변경 |

---

## 3. 시퀀스 흐름 (1-Photo 실시간 파이프라인)

```mermaid
sequenceDiagram
  autonumber
  participant User as Interface (UI)
  participant App as StagePipeline
  participant Reg as StageSourceRegistry
  participant ImgPort as ImageProcessorPort
  participant DiffPort as DiffEnginePort
  participant AsciiPort as AsciiConverterPort
  participant Schema as SchemaValidator
  participant Core as ShaveSession

  User->>App: 털 사진 업로드 (PNG, JPG, WEBP)
  App->>Reg: executeHandler(imageSource, targetCols, targetRows, onProgress)
  Reg->>ImgPort: processImageSource(image, cols, rows)
  ImgPort-->>Reg: { imageData, colors }
  Reg->>Reg: calculateAverageSkinTone(colors, skinLumThreshold)
  Reg->>DiffPort: computeHairCoordinates(colors, skinBaseColors, hairThreshold)
  DiffPort-->>Reg: plain DTO { hairPositions, skinBaseColors }
  Reg->>AsciiPort: convertToAsciiGrid(colors, targetCols, targetRows)
  AsciiPort-->>Reg: { textGrid, colorGrid }
  Reg-->>App: Raw StageDataDTO
  App->>Schema: validateStageData(stageData)
  Schema-->>App: 검증 완료 (Validated StageDataDTO)
  App->>Core: initializeSession(StageDataDTO)
  Core-->>App: 준비 완료 (SessionStatus.INIT)
  App-->>User: 60 FPS Canvas 게임 루프 및 초기 렌더링 시작
```

---

## 4. 60 FPS 성능 최적화 및 상태 머신 명세 (Performance & State Machine)

### 1) 1D `Uint8Array` 비트맵 및 Dirty Region 부분 렌더링
- **`HairGrid`**: $O(1)$ 고속 비트맵 조회 및 0B 가비지 컬렉션(GC) 부하 차단.
- **Dirty Region Partial Redraw**: 변경된 국소 셀만 프레임 배치로 다시 그려 1ms 미만의 렌더링 시간 유지.

### 2) 분리된 `ParticleSystem` 및 자율 rAF 제어
- 파티클의 생성, 중력/속도 감쇠 연산, 소멸 시 셀 복원, `requestAnimationFrame` 스케줄링을 `CanvasRenderer`로부터 완전 분리하여 독립적인 생명주기로 최적화 구동.

### 3) 세션 상태 머신 (`ShaveSession`)
```text
INIT ──(start)──> RUNNING ──(shave all)──> WON
                     │
                 (timeout) ──> TIMEOUT
```

---

## 5. 품질 및 최근 마일스톤 감사 내역 (Milestone Audit: TSK-009 ~ TSK-011)

| Task ID | 관련 이슈 | 발병 원인 (Root Cause) | 구현된 해결책 (Solution) | 검증 내역 (Verification) |
| --- | --- | --- | --- | --- |
| `TSK-009-01` | **[#86](https://github.com/ClarusIubar/shaving_him/issues/86)** | `DeltaDiffEngineAdapter`가 반환 배열에 `skinBaseColors` 프로퍼티를 몽키패치함 | 명시적 plain DTO (`{ hairPositions, skinBaseColors }`) 반환으로 규격화 | 단위 테스트 통과 (PR #97) |
| `TSK-009-02` | **[#87](https://github.com/ClarusIubar/shaving_him/issues/87)** | `DiffEnginePort` 추상 메서드 시그니처와 어댑터 구현체 간 파라미터 불일치 | `skinLumThreshold` 파라미터 규약 일치 및 LSP 계약 테스트 고정 | 계약 테스트 통과 (PR #97) |
| `TSK-009-03` | **[#88](https://github.com/ClarusIubar/shaving_him/issues/88)** | 스테이지 DTO 규격 파손 시 런타임 렌더러 및 도메인 크래시 위험 | `src/domain/schema-validator.js` 런타임 검증기 및 경계 가드 구현 | 스키마 테스트 통과 (PR #97) |
| `TSK-010-01` | **[#90](https://github.com/ClarusIubar/shaving_him/issues/90)** | `HUD` 모놀리스 클래스가 5개 이상의 뷰 로직을 혼자 담당하여 SRP 위반 | 4개 서브뷰 분할 및 하위 호환 Aggregate Facade로 재구성 | UI 테스트 통과 (PR #100) |
| `TSK-010-02` | **[#91](https://github.com/ClarusIubar/shaving_him/issues/91)** | `CanvasRenderer`에 털 파티클 물리 연산/애니메이션 루프가 비대하게 결합 | 독립 `ParticleSystem` 클래스로 분리 및 합성 | 파티클 테스트 통과 (PR #99) |
| `TSK-010-03` | **[#92](https://github.com/ClarusIubar/shaving_him/issues/92)** | `BrushController` 내부에 Bresenham 알고리즘이 내장되어 독립 테스트 불가 | `src/domain/line-rasterizer.js` 순수 유틸리티로 추출 | 래스터라이저 테스트 통과 (PR #98) |
| `TSK-011-01` | **[#94](https://github.com/ClarusIubar/shaving_him/issues/94)** | `tests/app/` 아래 브랜치 땜질용 18개 이상 파편화 테스트 파일 산재 | 도메인/유스케이스 단위(`tests/app/`, `tests/ui/`)로 완전 통합 정리 | 106개 테스트 PASS (PR #103) |
| `TSK-011-02` | **[#95](https://github.com/ClarusIubar/shaving_him/issues/95)** | 테스트 파일마다 인라인 Mock이 산발되어 유지보수성 저해 | `tests/helpers/dom-mock-harness.js` 표준 가상 하네스 구축 | 픽스처 테스트 통과 (PR #101) |
| `TSK-011-03` | **[#96](https://github.com/ClarusIubar/shaving_him/issues/96)** | `ScoreCalculator`/`HairGrid` 극단 경계값 및 대규모 그리드 스트레스 테스트 부재 | `tests/domain/boundary-mutation.test.js` 경계/돌연변이 테스트 보강 | 경계 테스트 통과 (PR #102) |
