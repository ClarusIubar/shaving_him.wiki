# 🪒 `shaving_him` 깃허브 공식 위키 (Official Wiki)

<div align="center">

![Version](https://img.shields.io/badge/version-v1.2.0--non--nullable--fail--fast-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Coverage](https://img.shields.io/badge/coverage-100%25%20Line%20%7C%20100%25%20Func-success?style=for-the-badge)
![Branch Coverage](https://img.shields.io/badge/branch-95.63%25-green?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-106%20passed-success?style=for-the-badge)

**사진 1장으로 즐기는 브라우저 실시간 아스키(ASCII) 면도 게임**  
[🌐 라이브 웹 앱 플레이](https://clarusiubar.github.io/shaving_him/) • [📦 GitHub 저장소](https://github.com/ClarusIubar/shaving_him) • [📋 패치노트](Release-Patch-Notes)

</div>

---

## 📚 위키 내비게이션 (Wiki Navigation)

| 위키 문서 | 주요 설명 | 바로가기 |
| :--- | :--- | :---: |
| 📋 **공식 릴리스 패치노트** | TSK-001부터 TSK-012까지 버전별 패치 내역, 버그 수정 및 GitHub 이슈 추적 | **[Release Patch Notes](Release-Patch-Notes)** |
| 📐 **구현된 아키텍처 의사결정 명세서** | 패턴 선택/배제 마트릭스, SRP/DIP/LSP/OCP 원칙 적용 및 간섭 통제 규칙 | **[Architecture Decision Matrix](Implemented-Architecture-Decision-Matrix)** |
| 🏛️ **아키텍처 명세서** | 5계층 모듈 구조, 1-Photo 실시간 파이프라인 시퀀스, DTO 스키마 가드 및 모듈 맵 | **[Architecture Specification](Architecture-Specification)** |

---

## 🌟 주요 시스템 아키텍처 및 특장점 (Key System Architecture)

### 1. 🖼️ 1-Photo 브라우저 실시간 파이프라인 & OCP 전략 핸들러
- 사용자가 업로드한 털 사진 1장(PNG, JPG, WEBP)으로부터 **서버 없이 브라우저 단에서 1초 이내**에 피부 톤 동적 추출, 털 영역 비트맵 디프(Diff), 아스키(ASCII) 아트 스테이지를 실시간 생성합니다.
- **`StageSourceRegistry` 및 Strategy Pattern**: JSON 프리셋(`JsonSourceHandler`)과 이미지 프로세싱(`ImageSourceHandler`)을 전략 객체로 분리하여 OCP(개방-폐쇄 원칙)를 완벽히 준수합니다.

### 2. 🛡️ 런타임 스키마 검증기 (`SchemaValidator`) & DTO 불변 계약
- `validateStageData(stageData)`를 통해 파이프라인 경계와 도메인 진입점에서 `cols`, `rows`, `totalHairCount`, `hairPositions`, `textGrid`, `colorGrid`의 규격을 엄격히 검증하여 부적격 데이터 침투를 100% 원천 차단합니다.
- `DeltaDiffEngineAdapter`의 배열 몽키패치를 제거하고 순수 plain DTO(`{ hairPositions, skinBaseColors }`) 반환 계약을 정규화하였습니다.

### 3. 🧩 UI/Interface 계층 SRP 컴포넌트 분할
- **`HUD` 모놀리스 분할**: 단일 클래스에 집중되었던 책임을 4개의 전용 서브 뷰(`StatsHUDView`, `StageSelectModalView`, `LoadingOverlayView`, `GameOverOverlayView`)로 분할하고, `HUD`는 이들을 조율하는 100% 하위 호환 Facade로 재구성되었습니다.
- **`ParticleSystem` 분리**: `CanvasRenderer` 내부의 털 파티클 물리 연산 및 자율 `requestAnimationFrame` 렌더 루프를 독립 컴포넌트로 분리하였습니다.
- **`LineRasterizer` 추출**: `BrushController` 내 Bresenham 2D 이산 보간 알고리즘을 순수 도메인 유틸리티로 독립시켰습니다.

### 4. ⚡ 엄격 Non-Nullable 불변식 & Fail-Fast 경계 검증 (`v1.2.0`)
- 내부 계층에 산재하던 무의미한 방어적 널 가드(`|| {}`, `|| 0`, `if (el)`) 및 은폐형 기본 파라미터를 전면 제거하고, 계층 경계에서 즉시 실패(`Fail-Fast`)하도록 표준화하였습니다.
- 4대 UI 서브뷰 전체(`StatsHUDView`, `StageSelectModalView`, `LoadingOverlayView`, `GameOverOverlayView`) 및 어댑터/도메인 모듈에 걸쳐 **100.00% 브랜치 커버리지**를 달성하였습니다.

---

## 🧪 품질 및 자동화 테스트 현황 (Strict RGR TDD & 100% Line/Func Coverage)

- **Node.js 공식 내장 테스트 러너 통과율**: **100% (106 / 106 Cases PASS)**
- **라인 커버리지 (Line %)**: **100.00%** (전체 19개 소스 파일)
- **함수 커버리지 (Funcs %)**: **100.00%** (전체 19개 소스 파일)
- **브랜치 커버리지 (Branch %)**: **95.63%** (전 계층 품질 기준치 `>= 90%` 초과 달성)

```text
ℹ ------------------------------------------------------------------------------
ℹ file                          | line % | branch % | funcs % | uncovered lines
ℹ ------------------------------------------------------------------------------
ℹ src                           |        |          |         | 
ℹ  adapters                     |        |          |         | 
ℹ   canvas-ascii-converter.js   | 100.00 |   100.00 |  100.00 | 
ℹ   canvas-image-processor.js   | 100.00 |    97.50 |  100.00 | 
ℹ   delta-diff-engine.js        | 100.00 |   100.00 |  100.00 | 
ℹ   static-json-stage.js        | 100.00 |    80.56 |  100.00 | 
ℹ  app                          |        |          |         | 
ℹ   composition-root.js         | 100.00 |   100.00 |  100.00 | 
ℹ   game-orchestrator.js        | 100.00 |    97.67 |  100.00 | 
ℹ   stage-pipeline.js           | 100.00 |   100.00 |  100.00 | 
ℹ   stage-source-handlers.js    | 100.00 |   100.00 |  100.00 | 
ℹ  domain                       |        |          |         | 
ℹ   game-policy.js              | 100.00 |   100.00 |  100.00 | 
ℹ   grid-geometry.js            | 100.00 |   100.00 |  100.00 | 
ℹ   hair-grid.js                | 100.00 |   100.00 |  100.00 | 
ℹ   line-rasterizer.js          | 100.00 |   100.00 |  100.00 | 
ℹ   schema-validator.js         | 100.00 |   100.00 |  100.00 | 
ℹ   score-calculator.js         | 100.00 |   100.00 |  100.00 | 
ℹ   shave-session.js            | 100.00 |   100.00 |  100.00 | 
ℹ  main.js                      | 100.00 |    87.93 |  100.00 | 
ℹ  ports                        |        |          |         | 
ℹ   ascii-converter.port.js     | 100.00 |   100.00 |  100.00 | 
ℹ   diff-engine.port.js         | 100.00 |   100.00 |  100.00 | 
ℹ   image-processor.port.js     | 100.00 |   100.00 |  100.00 | 
ℹ   stage-source.port.js        | 100.00 |   100.00 |  100.00 | 
ℹ  ui                           |        |          |         | 
ℹ   brush-controller.js         | 100.00 |    92.50 |  100.00 | 
ℹ   canvas-renderer.js          | 100.00 |    91.23 |  100.00 | 
ℹ   hud.js                      | 100.00 |    96.77 |  100.00 | 
ℹ   particle-system.js          | 100.00 |   100.00 |  100.00 | 
ℹ   sound-effects.js            | 100.00 |    83.78 |  100.00 | 
ℹ   views                       |        |          |         | 
ℹ    game-over-overlay-view.js  | 100.00 |   100.00 |  100.00 | 
ℹ    loading-overlay-view.js    | 100.00 |   100.00 |  100.00 | 
ℹ    stage-select-modal-view.js | 100.00 |   100.00 |  100.00 | 
ℹ    stats-hud-view.js          | 100.00 |   100.00 |  100.00 | 
ℹ ------------------------------------------------------------------------------
ℹ all files                     | 100.00 |    95.63 |  100.00 | 
ℹ ------------------------------------------------------------------------------
```
