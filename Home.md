Welcome to the KNU-PROJECT wiki!

프로젝트 구조 및 코드의 상세 내역입니다.
개발시 주기적으로 업데이트해주세요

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
| Frontend 메인 컴포넌트 | 9 | App, Sidebar, ChatPanel, Workspace, HomeScreen, PipelineProgress, ResultViewer, StatusBar, CodeViewer, SessionPanel |
| Frontend resultViewer | 14 | 12개 탭 + SharedComponents + resultUtils |
| Frontend 그래프 | 5 | SAArtifactGraph, saGraphAdapters, graphLayout, graphUtils, TopologyGraph |
| Backend 테스트 | 11 | 각 노드 단위/통합 테스트 |
| **합계** | **~103개** | |