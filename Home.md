Welcome to the KNU-PROJECT wiki!

프로젝트 구조 및 코드의 상세 내역입니다.
개발시 주기적으로 업데이트해주세요


# 디렉터리 개요

```text
navigator/
├─ electron/
│  ├─ main.js                 # Electron 메인 프로세스, 백엔드 사이드카 관리
│  └─ preload.js              # 렌더러 IPC 브리지
├─ src/
│  ├─ App.jsx
│  ├─ index.css
│  ├─ components/
│  │  ├─ Workspace, ChatPanel, SAArtifactGraph, …
│  │  ├─ ResultViewer.jsx     # 결과 셸(탭 라우팅)
│  │  ├─ resultViewer/        # 탭별 UI (Overview, RTM, Context, Topology, SA 전용 탭 등)
│  │  ├─ graphLayout.js       # 그래프 레이아웃
│  │  └─ graphUtils.js        # 그래프 유틸
│  └─ store/
│     ├─ useAppStore.js       # 통합 스토어(파이프라인·UI·세션 등)
│     ├─ storeHelpers.js
│     ├─ debounce.js
│     └─ slices/
│        ├─ wsSlice.js        # WebSocket 관련 액션/상태
│        └─ configSlice.js    # 설정 관련
├─ backend/
│  ├─ main.py                 # FastAPI 엔트리
│  ├─ version.py              # 기본 모델 등 공통 상수
│  ├─ transport/              # WebSocket / REST 핸들러
│  ├─ orchestration/
│  │  ├─ pipeline_runner.py   # 파이프라인 선택·실행 진입
│  │  └─ executor.py          # REST·WS 공통 실행·결과 shaping (PipelineExecutor)
│  ├─ pipeline/
│  │  ├─ graph.py             # LangGraph StateGraph 빌더, 파이프라인 레지스트리
│  │  ├─ state.py             # PipelineState (TypedDict 조합)
│  │  ├─ node_base.py         # @pipeline_node, NodeContext
│  │  ├─ utils.py             # LLM 호출·구조화 출력 공통
│  │  ├─ schemas/             # Pydantic 스키마 패키지 (core 등)
│  │  └─ nodes/               # PM/SA/채팅 단계별 노드
│  │     ├─ pm_phase1 … pm_phase5   # atomizer → … → context_spec
│  │     ├─ sa_phase1 … sa_phase8
│  │     ├─ sa_phase3_reverse.py, sa_reverse_module.py, sa_layer_heuristics.py, …
│  │     ├─ chat_revision.py, idea_chat.py
│  │     └─ sa_reverse_context.py
│  ├─ result_shaping/
│  │  ├─ result_shaper.py
│  │  ├─ sa_artifact_compiler.py
│  │  └─ container_config.py  # 컨테이너 다이어그램 그룹·레이어 매핑(프로젝트 커스터마이즈)
│  ├─ observability/
│  ├─ connectors/
│  ├─ Data/                   # 분석 결과 JSON, PROJECT_STATE
│  ├─ test/
│  ├─ requirements.txt
│  └─ .env.example
├─ index.html
├─ package.json
├─ run_v2.bat
└─ vite.config.js
```

# 파일 총 개요

| 카테고리 | 파일 수 | 주요 역할 |
|----------|---------|-----------|
| 루트 설정 | 6 | Vite/Tailwind/PostCSS/배치/HTML/npm |
| Electron | 2 | 데스크톱 셸, IPC preload |
| Backend 핵심 | 4 | main.py, version, requirements, pytest |
| Pipeline 코어 | 7 | state, graph, node_base, utils, ast_scanner, chroma, action_type |
| Pipeline 스키마 | 2 | Pydantic 모델(core.py + __init__.py) |
| Pipeline 노드 | 22 | PM 5단계 + SA 8단계(+sa_phase3_reverse, sa_phase5_schemas) + 채팅/아이디어 + 역분석 2개 + 휴리스틱 + atomizer + __init__ |
| Connectors | 2 | 폴더 스캔, 결과 저장 |
| Observability | 3 | 로깅, Prometheus 메트릭 |
| Orchestration | 3 | 파이프라인 실행/스트리밍 |
| Transport | 4 | WS/REST/커넥션 매니저 |
| Result Shaping | 4 | 결과 정형화, SA 산출물, 컨테이너 설정 |
| Frontend Store | 5 | Zustand 스토어(메인 + 슬라이스 2개 + 헬퍼 + 디바운스) |
| Frontend 메인 컴포넌트 | 10 | App, Sidebar, ChatPanel, Workspace, HomeScreen, PipelineProgress, ResultViewer, StatusBar, CodeViewer, SessionPanel |
| Frontend resultViewer | 14 | 12개 탭 + SharedComponents + resultUtils |
| Frontend 그래프 | 5 | SAArtifactGraph, saGraphAdapters, graphLayout, graphUtils, TopologyGraph |
| Backend 테스트 | 11 | 각 노드 단위/통합 테스트 |
| **합계** | **~103개** | |