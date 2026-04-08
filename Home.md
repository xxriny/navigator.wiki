Welcome to the KNU-PROJECT wiki!
# 프로젝트 분석서


## 1. 루트 설정 파일

### index.html (29줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1 | `<!DOCTYPE html>` | HTML5 문서 선언 |
| 2 | `<html lang="ko">` | 한국어 UI 앱 명시 |
| 3–24 | `<head>` | 메타 태그, `<title>PM Agent Pipeline v2</title>`, Pretendard·Inter·JetBrains Mono 웹폰트 링크, `<style>` 블록(다크 배경 `#0f172a`, Pretendard 기본 폰트) |
| 25–28 | `<body>` | `#root` div, Vite 엔트리(`/src/main.jsx`) 모듈 로드 |

### package.json

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–5 | `name`, `version`, `description`, `main` | 프로젝트명 `pm-agent-pipeline-v2`, v2.0.0, `electron/main.js` 진입점 |
| 6–15 | `scripts` | `dev`→concurrently(vite+electron), `dev:vite`→Vite, `dev:electron`→wait-on+electron, `build`→Vite 빌드, `build:electron`→electron-builder, `start`→electron, `backend`→python main.py |
| 16–23 | `dependencies` | `@monaco-editor/react`, `lucide-react`, `react` 18.3, `react-dom`, `react-resizable-panels`, `reactflow` 11.11, `zustand` 4.5 |
| 24–35 | `devDependencies` | `@types/react`, `@types/react-dom`, `@vitejs/plugin-react`, `autoprefixer`, `concurrently`, `electron` 31, `electron-builder`, `postcss`, `tailwindcss` 3.4, `vite` 5.3, `wait-on` |

### vite.config.js (23줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–3 | import | `defineConfig`, `react` 플러그인, `path` |
| 5–22 | `defineConfig` | `base: "./"`, `root: "."`, `@` → `src/` 별칭, React 플러그인, dev 서버 포트 5173(`strictPort`), `build: { outDir: "dist", emptyOutDir: true }` |

### tailwind.config.js (22줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–3 | `export default`, `content` | `./index.html`, `./src/**/*.{js,jsx,ts,tsx}` 대상 |
| 4–20 | `theme.extend` | 커스텀 다크 컬러(`slate-850: #141c2e`, `slate-950: #0b1120`), `fontFamily`(sans: Pretendard+Inter, display: Inter, mono: JetBrains Mono+Fira Code) |
| 21–22 | `plugins` | 빈 배열 |

### postcss.config.js (6줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–6 | `export default` | `tailwindcss` + `autoprefixer` 플러그인 적용 |

### run_v2.bat (42줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–5 | 초기 설정 | `@echo off`, `setlocal`, `title PM Agent Pipeline v2`, `cd /d "%~dp0"` |
| 7–10 | kill 이전 프로세스 | `taskkill /f /im node.exe`, `python.exe`, `electron.exe` — 3종 프로세스 강제 종료 |
| 12–13 | Vite 서버 시작 | `start /b cmd /c "npm run dev:vite > vite.log 2>&1"` |
| 15–31 | Vite 대기 루프 | PowerShell `TcpClient`로 localhost:5173 포트 폴링, 최대 90초 대기, 실패 시 vite.log 출력 |
| 33–34 | Electron 시작 | `npm run dev:electron` 실행 |
| 36–42 | 정리 | `taskkill` node/python 종료, `pause` |

---

## 2. Electron 레이어

### electron/main.js (~358줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–17 | JSDoc 주석 | 역할 설명(포트 할당, Python 실행, health 폴링, IPC, 종료 처리), v2.2 EPIPE 수정 변경 이력 |
| 19–23 | import | `electron`(app, BrowserWindow, ipcMain, Menu, dialog, nativeTheme), `child_process.spawn`, `path`, `net`, `http` |
| 26–30 | 상태 변수 | `mainWindow`, `pythonProcess`, `backendPort`, `isQuitting` — 런타임 상태 |
| 32–35 | 경로 설정 | `isDev`(app.isPackaged), `BACKEND_DIR` — 개발/프로덕션 백엔드 디렉토리 분기 |
| 38–44 | EPIPE 방어 | `process.stdout/stderr.on("error")` — EPIPE 크래시 방지 전역 핸들러 |
| 46–57 | `safeLog()` / `safeError()` | EPIPE 안전 로깅 래퍼 함수 |
| 68–78 | `findFreePort()` | `net.createServer().listen(0)` — OS 임시 포트 동적 할당 |
| 87–145 | `startPythonBackend(port)` | `spawn("python", ["main.py", "--port", port])`, stdio pipe, PYTHONUNBUFFERED, stdout/stderr EPIPE 방어 핸들러 |
| 152–190 | `waitForBackend(port)` | `http.get(/health)` 폴링 최대 60회(500ms 간격, 30초), 200 응답 대기 |
| 194–238 | `killPythonProcess()` | stdout/stderr 파이프 destroy → Windows `taskkill /pid /f /t` 또는 Unix SIGTERM/SIGKILL 종료 |
| 242–275 | `createWindow()` | BrowserWindow(1600×1000, minWidth 1200, `titleBarStyle: "hidden"`, `titleBarOverlay`, nativeTheme dark), preload, Vite DEV URL 또는 dist/index.html, maximize, 메뉴 제거 |
| 286–313 | IPC 핸들러 | `get-backend-port`→포트 반환, `select-folder`→폴더 다이얼로그, `get-backend-status`→포트+running 상태 |
| 319–340 | `app.whenReady()` | findFreePort → startPythonBackend → waitForBackend → createWindow, macOS activate 처리 |
| 343–358 | 종료 처리 | `window-all-closed`→앱 종료(macOS 제외), `before-quit`/`will-quit`→killPythonProcess 호출 |

### electron/preload.js (~33줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–11 | JSDoc 주석 | contextBridge 역할 설명, React 사용 예시(`window.electronAPI.getBackendPort()`) |
| 12 | import | `contextBridge`, `ipcRenderer` |
| 14–33 | `electronAPI` | `getBackendPort()`→포트 번호, `getBackendStatus()`→{port, running}, `selectFolder()`→폴더 경로 — IPC invoke 래퍼 노출 |

---

## 3. Backend — 핵심 구조

### backend/version.py (7줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 3 | `APP_VERSION = "2.2.0"` | 앱 버전 |
| 5 | `DEFAULT_MODEL = "gemini-2.5-flash"` | 기본 LLM 모델 |
| 6 | `DEFAULT_TEMPERATURE = 0.3` | 기본 temperature |
| 7 | `MAX_LLM_RETRIES = 3` | LLM 호출 최대 재시도 |

### backend/requirements.txt (12줄)

| 라인 | 패키지 | 역할 |
|------|--------|------|
| 1–2 | `fastapi>=0.104.0`, `uvicorn[standard]>=0.24.0` | HTTP 서버 |
| 3 | `websockets>=12.0` | WS 통신 |
| 4 | `python-dotenv>=1.0.0` | `.env` 로드 |
| 5 | `pydantic>=2.5.0` | 데이터 검증 |
| 6–8 | `langchain-google-genai`, `langgraph`, `google-genai` | LLM 파이프라인 |
| 9 | `networkx>=3.0` | 그래프 알고리즘 |
| 10 | `chromadb>=0.3.21` | 벡터 DB |
| 11–12 | `structlog>=24.0.0`, `prometheus_client>=0.20.0` | 관측성 |

### backend/pytest.ini (4줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–4 | `testpaths`, `markers` | 테스트 디렉토리 `test`, `regression` 마커 정의 |

### backend/main.py (87줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–14 | docstring | 모듈 설명 — 계층 구조(transport/orchestration/result_shaping/observability), usage: `python main.py --port 8765` |
| 16–23 | import | `os`, `sys`, `argparse`, `asynccontextmanager`, `FastAPI`, `CORSMiddleware`, `APP_VERSION` |
| 26–28 | 경로 설정 | `ROOT` 자동 감지, `sys.path` 등록 |
| 31–34 | dotenv | `.env` UTF-8 로드(ImportError 시 무시) |
| 37–41 | 계층 임포트 | `rest_router`, `websocket_pipeline`, `make_metrics_app`, `get_logger` |
| 43 | `ALLOWED_ORIGIN_REGEX` | `^(null\|https?://(127\.0\.0\.1\|localhost)(:\d+)?)$` — CORS 정규식 |
| 47–49 | `lifespan` | asynccontextmanager — startup/shutdown 로그만 출력(DB 초기화 없음) |
| 53–67 | FastAPI 앱 | `app = FastAPI(title, version, lifespan)`, CORS(`allow_origins=[]`, `allow_origin_regex`로 localhost만 허용) |
| 70 | 라우터 등록 | `app.include_router(rest_router)` |
| 71 | WS 라우트 | `app.add_api_websocket_route("/ws/pipeline", websocket_pipeline)` — 경로 `/ws/pipeline` |
| 74–76 | Prometheus | `make_metrics_app()` → `/metrics` 마운트(설치 시 활성) |
| 80–87 | `__main__` | `argparse`로 `--port`(기본 8765)/`--host`(기본 `127.0.0.1`) 파싱, `uvicorn.run()` |

---

## 4. Backend — pipeline 패키지

### backend/pipeline/__init__.py

| 라인 | 코드 | 설명 |
|------|------|------|
| — | (빈 파일) | 패키지 초기화 |

### backend/pipeline/action_type.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 3 | `ANALYSIS_ACTION_TYPES` | `{"CREATE","UPDATE","REVERSE_ENGINEER"}` 집합 |
| 5–8 | `normalize_action_type()` | `.upper()` 후 집합 포함 검증, 미포함 시 예외 |

### backend/pipeline/state.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–15 | import | `TypedDict`, `Annotated`, `typing` |
| 17–21 | `_merge_thinking_logs()` | 리스트 누적 리듀서 — 여러 노드의 thinking_log 병합 |
| 24–28 | `_keep_last_step()` | 마지막 current_step 값 유지 리듀서 |
| 32–37 | `_BaseState` | `api_key`, `model`, `run_id`, `error`, `thinking_log`(Annotated), `current_step`(Annotated) |
| 40–70 | `_AnalysisFields` | `input_idea`, `project_context`, `source_dir`, `action_type`, `requirements_rtm`, `semantic_graph`, `context_spec`, `sa_phase1`~`sa_phase8`, `sa_artifacts`, `sa_output` 등 분석 단계 필드 |
| 73–77 | `_ChatFields` | `user_request`, `chat_history`, `agent_reply`, `previous_result` — 수정 모드 필드 |
| 80–84 | `_IdeaFields` | `idea_ready`, `idea_summary`, `suggested_mode` — 아이디어 발산 필드 |
| 88–92 | `PipelineState` | `_BaseState + _AnalysisFields + _ChatFields + _IdeaFields` 통합 TypedDict |
| 102–109 | `sget()` | 안전한 state 딕셔너리 접근 헬퍼(KeyError 방지, 기본값 반환) |
| 112–118 | `make_sget()` | curried `sget` 반환 — 노드 상단에서 `sget = make_sget(state)` 패턴 |

### backend/pipeline/node_base.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 14–22 | `NodeContext` 데이터클래스 | `state`, `sget`, `api_key`, `model`, `node_name` — 노드 공통 실행 문맥 |
| 24–26 | `thinking_log` property | thinking_log 리스트 반환 |
| 29–89 | `@pipeline_node` 데코레이터 | (1) `sget` 자동 초기화, (2) `api_key`/`model` 추출, (3) thinking_log 누적, (4) try-except 안전망 → 에러 시 `{"error": msg, "current_step": "error"}` 반환 |

### backend/pipeline/graph.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 25–36 | `_PipelineRegistry` | 싱글턴 캐시 — 파이프라인 그래프 재생성 방지 |
| 68 | `SA_EARLY_TERMINATION_STATUSES` | `{"Error"}` — SA 조기 종료 조건 |
| 71 | `PM_INPUT_READINESS_FAILURE_STATUSES` | `{"Needs_Clarification","Error","Completed_with_errors"}` |
| 72–92 | `_check_status()` | 조기 종료 라우터 — SA Error→END, PM 실패→END |
| 95–110 | `_add_all_analysis_nodes()` | 모든 분석 노드(atomizer~sa_phase8+reverse) 등록 |
| 113–121 | `_wire_linear_pipeline()` | 순차 파이프라인 배선(START→chain→END) + 조건부 라우팅 |
| 137 | `_CREATE_CHAIN` | 12개 노드 튜플(atomizer→prioritizer→rtm_builder→semantic_indexer→context_spec→sa_phase3→sa_phase4→sa_phase5→sa_phase6→sa_phase7→sa_phase8→sa_reverse_context) |
| 142 | `_UPDATE_CHAIN` | 15개 노드 튜플(sa_phase1→PM 5단계→sa_phase2~sa_phase8) |
| 147 | `_REVERSE_CHAIN` | 8개 노드 튜플(sa_phase1→sa_phase3→sa_phase4→sa_phase5→sa_phase6→sa_phase7→sa_phase8) |
| 151–174 | 파이프라인 빌더 | `_build_analysis_pipeline()`, `_get_create_pipeline()`, `get_update_sa_pipeline()`, `get_reverse_sa_pipeline()` |
| 177–215 | 공개 API | `get_analysis_pipeline(action_type)`, `get_revision_pipeline()`, `get_idea_pipeline()` — StateGraph 빌드 |
| 234–266 | 라우팅 맵 | `get_pipeline_routing_map()`, `get_revision_routing_map()`, `get_idea_chat_routing_map()` |

### backend/pipeline/ast_scanner.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 8–21 | 상수 | `_PYTHON_EXTS`, `_JS_EXTS`, `_MAX_FILE_BYTES`(5MB), `_SKIP_DIRS`, `_JS_IMPORT_RE` |
| 34–36 | `_should_skip_dir()` | `__pycache__`, `node_modules` 등 무시 판정 |
| 41–67 | `_parse_python_file()` | Python AST 파싱 → 함수/메서드 시그니처 추출 |
| 70–95 | `_collect_python_imports()` | Python import 구문 추출 |
| 108–136 | `_parse_js_file()` / `_collect_js_imports()` | JS/TS 정규식 기반 함수/import 추출 |
| 139–167 | `_enumerate_source_files()` / `_language_for_suffix()` / `_entrypoint_hint()` | 소스 파일 열거, 언어 판정, 진입점 감지 |
| 176–251 | 내부 임포트 해석 | Python/JS import 후보 경로 생성 → 내부 import 필터링 |
| 256–286 | `extract_functions()` | **공개 API** — 소스 함수 목록 추출(최대 300개 토큰 제한) |
| 289–324 | `extract_file_inventory()` | **공개 API** — 파일 인벤토리 + 내부 import 관계 반환 |
| 327–345 | `summarize_for_llm()` | **공개 API** — 함수 목록을 LLM 프롬프트용 텍스트 변환 |

### backend/pipeline/utils.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 16 | `_CACHE_LIMIT` | 32개 LRU 캐시 제한 |
| 21–25 | `LLMResult` 데이터클래스 | `parsed`, `usage`, `thinking` — LLM 호출 결과 |
| 28–37 | 캐시 유틸 | `_make_llm_cache_key()`, `_remember_cache_entry()` — `(key:model:temp)` 키 LRU |
| 39–59 | `_get_effective_key()` | 인자 우선 → `os.environ["GEMINI_API_KEY"]` 폴백 → 예외 |
| 65–83 | `get_llm()` | `ChatGoogleGenerativeAI` 싱글턴 캐싱(threading.Lock 보호) |
| 86–117 | `_retry_loop()` | Self-Correction 재시도 루프(MAX_LLM_RETRIES회, validator 콜백) |
| 121–165 | `call_structured()` | **공개 API** — `with_structured_output()` 호출 → `LLMResult[T]` 반환 |
| 168–195 | `call_structured_with_usage()` / `call_structured_with_thinking()` | 하위 호환 래퍼 |
| 200–240 | `_get_raw_client()` / `call_gemini()` | `google.genai` 직접 API 호출(비구조화 텍스트) |
| 243–269 | JSON/thinking 추출 | `extract_json_block()`, `parse_json_safe()`, `extract_thinking()` |
| 272–286 | `to_serializable()` | Pydantic/set/Enum 등 재귀 직렬화 변환 |

### backend/pipeline/chroma_client.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 8 | `CHROMA_DB_PATH` | `backend/Data/chroma_db` |
| 11–12 | 싱글턴 | `_client`, `_collection` — Optional 전역 변수 |
| 15–24 | `_init_chroma()` | `PersistentClient` 초기화, 컬렉션 `pm_agent_knowledge` |
| 27–56 | `add_knowledge()` | REQ_ID↔소스코드 매핑 벡터 저장, `run_id` 메타데이터 |
| 59–78 | `delete_by_run_id()` | 특정 실행 결과 삭제 |
| 81–115 | `search_similar()` | 코사인 유사도 검색(top_k=5) |
| 118–125 | `get_collection_stats()` | 컬렉션 문서 수 반환 |

---

## 5. Backend — pipeline/schemas

### backend/pipeline/schemas/__init__.py

| 라인 | 코드 | 설명 |
|------|------|------|
| 1–2 | `from .core import *` | 모든 스키마 re-export |

### backend/pipeline/schemas/core.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 9–25 | PM 우선순위 스키마 | `PrioritizedRequirement`(REQ_ID, category, description, priority, rationale), `PrioritizerOutput`(thinking, requirements) |
| 28–47 | RTM 스키마 | `RTMRequirement`(REQ_ID + depends_on, test_criteria), `RTMBuilderOutput` |
| 50–84 | 시맨틱 그래프 | `CodeFunctionLink`(file, func_name, lineno, confidence), `SemanticNode`(id, label, category, tags, code_links), `SemanticEdge`(source, target, relation), `SemanticIndexerOutput` |
| 87–116 | 컨텍스트 스키마 | `ContextSpecOutput`(summary, key_decisions, tech_stack_suggestions, risk_factors 등), `ReverseContextOutput`(REVERSE 전용 경량 요약) |
| 119–166 | SA3 역분석 스키마 | `EvidenceSummary`(evidence_quality_score, scanned_files 등), `ScoreBreakdownItem`(code, delta, message), `SA3Output`(status, complexity_score, diagnostic_code, score_breakdown) |
| 169–176 | `SAStatusEnum` | `Pass`, `Needs_Clarification`, `Fail`, `Skipped`, `Warning_Hallucination_Detected`, `Error` |
| 178–235 | SA Phase 1–8 스키마 | `SAStatus`(base) → `SAPhase1Output`~`SAPhase8Output` — 각 SA 단계별 출력 상속 스키마 |
| 238–248 | `SAOutput` | 8개 SA 단계 종합 산출물 aggregator |

---

## 6. Backend — pipeline/nodes (22개 파일, 노드 함수 15개 + 스키마/유틸)

### backend/pipeline/nodes/__init__.py

| 라인 | 코드 | 설명 |
|------|------|------|
| — | (빈 파일) | 패키지 초기화 |

### backend/pipeline/nodes/atomizer.py 

| 라인 | 코드 | 설명 |
|------|------|------|
| 3–6 | `AtomicRequirement` | Pydantic 스키마 — `REQ_ID`, `category`, `description` |
| 8–13 | `AtomizerMetadata` | `project_name`, `action_type`, `status`, `total_requirements` |
| 15–19 | `AtomizerOutput` | `thinking_process`, `metadata`, `clarification_questions`, `atomic_requirements` |
| 22–30 | `PM_SYSTEM_PROMPT` | MECE 기반 요구사항 분해 지시 상수 |
| 32–42 | `REVERSE_SYSTEM_PROMPT` | 역공학 모드 — 환각 방지 가드레일 포함 |

### backend/pipeline/nodes/pm_phase1.py (140줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 7–9 | `PM_SYSTEM_PROMPT` | CREATE/UPDATE 모드 PM 프롬프트 상수 |
| 36–65 | `REVERSE_SYSTEM_PROMPT` | REVERSE 모드 가드레일 프롬프트 |
| 68–138 | `atomizer_node()` | `action_type` 감지 → 모드별 프롬프트 선택 → `call_structured(AtomizerOutput)` LLM 호출 → `requirements_rtm` 저장 |

### backend/pipeline/nodes/pm_phase2.py (55줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 7–10 | `SYSTEM_PROMPT` | MoSCoW 우선순위 분류 지시 |
| 13–54 | `prioritizer_node()` | LLM에 Must/Should/Could 분류 지시, 실패 시 기본 우선순위 할당 |

### backend/pipeline/nodes/pm_phase3.py (185줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 20–27 | `SYSTEM_PROMPT` | 의존성 매핑 규칙 상수 |
| 30–62 | `_validate_dependency_quality()` | 자기참조, 존재하지 않는 ID, 빈 의존성 >20%, 순환참조 검출 |
| 65–184 | `rtm_builder_node()` | Self-Correction 루프 — 1차 LLM 호출 → 검증 → 불합격 시 피드백 포함 재시도 |

### backend/pipeline/nodes/pm_phase4.py (211줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 13–24 | `GRAPH_SYSTEM_PROMPT` | 시맨틱 그래프 생성 지시 |
| 27–35 | `_dedupe_semantic_edges()` | 양방향 관계 정규화 + 중복 엣지 제거 |
| 41–52 | 코드 매핑 스키마 | `_FuncMapping`, `_CodeMappingOutput` — REQ_ID↔함수 매핑 |
| 54–59 | `CODE_MAPPING_SYSTEM_PROMPT` | 코드↔요구사항 시맨틱 링킹 지시 |
| 62–211 | `semantic_indexer_node()` | 지식 그래프 생성 + `ast_scanner` 소스 스캔 → 요구사항-코드 매핑 + ChromaDB 저장 |

### backend/pipeline/nodes/pm_phase5.py (392줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 15–19 | `SYSTEM_PROMPT` | 컨텍스트 명세서 생성 지시 |
| 22–48 | `_build_tech_stack_details()` | manifest 증거 기반 기술 스택 상세 빌드 |
| 50–97 | `_save_project_state_md()` | PROJECT_STATE.md 파일 → `backend/Data/{timestamp}_{hash}_{name}_PROJECT_STATE.md` 저장 |
| 100–392 | `context_spec_node()` | 롤링 컨텍스트 명세서 빌드 — 이전 SA 결과 + 사용자 프롬프트 합성 |

### backend/pipeline/nodes/chat_revision.py (442줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 9–54 | Pydantic 스키마 | `RTMRevision`(신규 항목), `RTMRequirementPatch`(부분 수정), `ChatRevisionPatchOutput`(added/modified/deleted 목록) |
| 57–90 | `SYSTEM_PROMPT` | 패치 기반 수정 에이전트 지시(전체 재작성 금지) |
| 93–149 | `chat_revision_node()` | 사용자 요청 → 범위 선택 → LLM 패치 생성 → RTM 인메모리 적용 |
| 160–317 | 내부 헬퍼 | `_normalize_rtm()`, `_normalize_semantic_graph()`, `_select_revision_context()`(광범위/타겟 분기), `_extract_req_ids()`, `_tokenize_request()`, `_build_adjacency()`, `_is_broad_revision_request()` |
| 320–407 | 패치 적용 | `_apply_revision_patch()`(추가/수정/삭제 병합), `_merge_context_spec()` |

### backend/pipeline/nodes/idea_chat.py (101줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 6–36 | `SYSTEM_PROMPT` | PM AI 어시스턴트 — 아이디어 발전 + 분석 준비 감지 |
| 39–100 | `idea_chat_node()` | 대화형 아이디어 발산 → `parse_json_safe()` 응답 파싱 + 텍스트 폴백 → `idea_ready` 플래그 반환 |

### backend/pipeline/nodes/sa_phase1.py (355줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 8–15 | `SAPhase1LLMOutput` | 코드 분석 출력 스키마(thinking, status, confidence, assessment, modules, concerns) |
| 17–29 | `SYSTEM_PROMPT` | SA 아키텍트 코드 구조 분석 지시 |
| 32–42 | `_safe_read_text()` | 인코딩 오류 방어 파일 읽기 |
| 45–163 | `_detect_framework_evidence()` | `package.json`/`requirements.txt`/`pyproject.toml` 파싱 → 프레임워크 감지 |
| 166–194 | `_build_representative_function_sample()` | 대표 함수 샘플 선발(LLM 입력 크기 제한) |
| 197–354 | `sa_phase1_node()` | 프로젝트 전체 AST 스캔 → 프레임워크 감지 → LLM 아키텍처 평가 |

### backend/pipeline/nodes/sa_phase2.py (92줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 7–17 | 스키마 | `RequirementImpact`(req_id, impact_level, change_type, side_effects), `GapReportOutput` |
| 19–23 | `IMPACT_SYSTEM_PROMPT` | 요구사항별 영향 분석 지시 |
| 25–91 | `sa_phase2_node()` | 시맨틱 그래프에서 touched files 추출 → 갭 리포트(충족 불가 요구사항 식별) |

### backend/pipeline/nodes/sa_phase3.py (199줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 12–17 | `FeasibilityOutput` | 타당성 스키마(status, complexity_score, reasons, alternatives, high_risk_reqs) |
| 19–75 | 시스템 프롬프트 | CREATE/REVERSE 모드별 타당성 평가 지시문 |
| 78–92 | `_validate_rtm_schema()` | RTM 구조 + REQ_ID 존재 검증 |
| 97–199 | 핸들러 + 노드 | `_handle_reverse()`(역분석 위임), `_handle_create_update()`(LLM 타당성), `sa_phase3_node()`(디스패처) |

### backend/pipeline/nodes/sa_phase3_reverse.py (397줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 18–55 | 스키마 | `ReverseEvidence`(scanned_files, frameworks, test 존재, observability 등), `ReverseAssessment` |
| 59–174 | 내부 헬퍼 | `_validate_phase1_readiness()`, `_safe_read_text()`, `_path_exists()`, `_grep_any(root, tokens)`(임의 토큰 검색), `_detect_tests()`, `_clamp_score()`, `_append_unique()` |
| 177–309 | 증거 수집 + 평가 | `_collect_reverse_evidence()`(코드 시그널 수집), `_assess_reverse_maintainability()`(규칙 기반 점수화) |
| 312–397 | `assess_reverse()` | 역공학 유지보수성 평가 메인 함수 |

### backend/pipeline/nodes/sa_phase4.py (119줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 8–10 | `PackageExtractionOutput` | 패키지 추출 스키마(thinking, proposed_packages) |
| 24–60 | PyPI 검증 | `_verify_pypi_package()`(HEAD 요청), `_verify_pypi_packages_parallel()`(`ThreadPoolExecutor` 4워커, 4초 타임아웃) |
| 63–118 | `sa_phase4_node()` | 기술 스택 → PyPI 패키지 추출 + 존재 검증 |

### backend/pipeline/nodes/sa_phase5.py (103줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 10–102 | `sa_phase5_node()` | Clean Architecture 4레이어(Presentation/Application/Domain/Infrastructure) 매핑 — LLM 매핑 + `score_layers()` 휴리스틱 폴백 |

### backend/pipeline/nodes/sa_phase5_schemas.py (86줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 7–18 | 매핑 스키마 | `RequirementMapping`(REQ_ID, layer, reason), `ArchitectureMappingOutput`(thinking, pattern_name, mapped_requirements) |
| 21–32 | 모듈 라벨 스키마 | `ModuleFunctionalLabel`(canonical_id, functional_name), `ModuleLabelBatchOutput` |
| 36–73 | 시스템 프롬프트 | `MAPPING_SYSTEM_PROMPT`(레이어 매핑), `MODULE_LABEL_SYSTEM_PROMPT`(한국어 기능명) |

### backend/pipeline/nodes/sa_phase6.py (134줄) — `@pipeline_node` 사용

| 라인 | 코드 | 설명 |
|------|------|------|
| 8–31 | 보안 스키마 | `RoleDefinition`, `AuthzMatrixItem`(restriction_level: Public/Authenticated/Authorized/InternalOnly), `TrustBoundary`, `SecurityDesignOutput` |
| 33–42 | `SECURITY_SYSTEM_PROMPT` | RBAC + Trust Boundary 설계 지시 |
| 46–133 | `sa_phase6_node()` | **`@pipeline_node("sa_phase6")` 데코레이터**, `NodeContext` 수신 — RBAC 역할 정의, AuthZ 매트릭스, Trust Boundaries 생성 |

### backend/pipeline/nodes/sa_phase7.py (137줄)

| 라인 | 코드 | 설명 |
|------|------|------|
| 7–22 | 스키마 | `InterfaceContract`(contract_id, layer, interface_name, input_spec, output_spec, error_handling), `Phase7Output`(interface_contracts, guardrails) |
| 24–35 | `INTERFACE_SYSTEM_PROMPT` | 모듈 간 통신 계약 + 개발 가드레일 지시 |
| 38–137 | `sa_phase7_node()` | phase5/6 결과 기반 인터페이스 계약 + 보안/무결성 가드레일 생성 |
