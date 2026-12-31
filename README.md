# Carrot Web Live Demo

**[데모 열기 · Open the demo](https://demopilot.joongyu.co.kr/)**

[ajouatom/openpilot](https://github.com/ajouatom/openpilot) `joongyu01/carrot-wip-dev` 브랜치(carrot-wip + 준규 개발분)와 `carrot-wip` 브랜치([`/wip/`](https://demopilot.joongyu.co.kr/wip/))의 Carrot Web을 기기 없이 브라우저에서 실행하는 비공식 데모입니다.
화면을 흉내 내 다시 만든 것이 아니라, **upstream 코드를 그대로** 돌립니다.

- 웹 UI: upstream `selfdrive/carrot/web`을 upstream 빌드 스크립트(`npm run build`)로 빌드한 결과물
- 서버: upstream `selfdrive/carrot/server`(aiohttp)를 [Pyodide](https://pyodide.org)로 브라우저 안에서 실행하고, 모든 `/api/*` 요청을 실제 라우트 핸들러가 처리

그래서 설정 카탈로그, 차량 선택, 첫 설치 인트로, 값 범위 검사, 변경 이력, 프로필, 백업/복원이 기기에서와 같은 코드로 동작합니다.

```mermaid
flowchart LR
    subgraph Browser["브라우저 · Browser"]
        direction LR
        ui["Carrot Web<br/>설정 화면"] <-->|"/api/*"| server["Pyodide Worker<br/>Python · aiohttp"]
        server <-->|"설정 읽기·쓰기"| db[("IndexedDB<br/>로컬 저장")]
    end
```

## 자동 업데이트

GitHub Actions가 추적하는 세 경로의 브랜치 최신 커밋을 확인하고, 하나라도 바뀌었으면 전부 다시 빌드합니다. 예약 실행은 15분 간격으로 걸어 두었지만 GitHub가 대부분 건너뜁니다(11-16 기준 실제로는 4~8시간에 한 번). 그래서 `joongyu01/carrot-wip-dev`에 push할 때마다 배포를 바로 요청합니다.

```bash
gh workflow run deploy.yml -R joongyu01/Pilot_Demo
```

웹에서는 Actions → Deploy live demo → Run workflow와 같습니다. 각 경로는 다음 순서로 진행합니다(`tools/build_target.sh`).

1. upstream에서 웹과 서버에 필요한 경로만 sparse clone
2. 웹 빌드 → 사이트 조립 (`tools/build_site.py`)
3. 백엔드 검사: 서버 코드를 네이티브 Python으로 부팅해 핵심 API 확인 (`tools/smoke_backend.py`)
4. 브라우저 검사: Chromium에서 데모를 실제로 띄워 인트로, 설정, 저장, 경로 누수 확인 (`tests/e2e.mjs`)
5. 통과하면 GitHub Pages에 배포하고, 배포한 upstream 커밋을 `state/upstream.json`에 기록

검사에 실패하면 배포하지 않습니다. 직전 정상 버전이 계속 서비스되고, 실패한 실행은 Actions 탭에 남습니다. 블루투스 화면 검사만은 예외로, 실패하면 실행 요약에 경고를 남기고 나머지 최신 코드는 배포합니다.

## 브랜치 미리보기

같은 파이프라인으로 개발 브랜치 하나를 메인 데모 옆 하위 경로에 함께 배포합니다(`deploy.yml`의 `PREVIEW_*`).

| 경로 | 브랜치 |
|---|---|
| [`/`](https://demopilot.joongyu.co.kr/) | `ajouatom/openpilot` `joongyu01/carrot-wip-dev` (설정 카탈로그 전체: Joongyu Lab 그룹 포함) |
| [`/dev/`](https://demopilot.joongyu.co.kr/dev/) | `ajouatom/openpilot` `joongyu01/carrot-wip-dev` (계기판 연동 화면이 여는 경로) |
| [`/wip/`](https://demopilot.joongyu.co.kr/wip/) | `ajouatom/openpilot` `carrot-wip` (주인 브랜치 최신) |

- 하위 경로도 빌드 → 백엔드 검사 → 브라우저 검사를 통과해야 배포되고, 배포한 커밋은 `state/preview.json`·`state/wip.json`에 남습니다.
- 브라우저 저장소가 경로마다 분리되어(IndexedDB `/data-dev`, `/data-wip`) 한 경로에서 바꾼 값이 다른 경로에 섞이지 않습니다.
- 브랜치가 삭제되면(병합 후 등) 그 경로는 건너뜁니다. 다른 브랜치로 바꾸려면 `deploy.yml`의 `*_BRANCH`·`*_PATH`만 고칩니다.

## 계기판 함께 보기

[계기판 연동 화면](https://www.joongyu.co.kr/cluster/?pilot=1)에서 `/dev/`의 실제 설정 UI를 함께 엽니다. **테스트 칸 / 테스트 값 → 데모에 적용** 또는 아래 데모 설정을 바꾸면 양쪽 화면이 갱신됩니다. 예: 45 / 8은 왼쪽 점선, 21 / 240과 241은 관찰된 중앙 경고 문구입니다.

- 연결 설정은 `ClusterLaneTest`, `ClusterLaneTestValue`, `ClusterLaneTestFrom`, `ClusterLaneTestTo`뿐이며 쓰기는 앞의 두 키만 허용합니다. 다른 데모 설정이 계기판에 효과가 있는 것으로 표시하지 않습니다.
- 배포한 개발 브랜치에서 시험 칸과 DBC 비트 정의를 함께 추출합니다. 계기판의 지원 정의와 다르면 반영을 멈춥니다. 칸 자동 순회(-1)는 미지원, 값 순회(-1~-4)는 지원합니다.
- 서로 허용한 HTTPS 주소와 실제 iframe 창만 연결합니다. 설정은 해당 iframe의 브라우저 저장소에 저장되고 실차·CAN 송신과 연결되지 않습니다. 브라우저의 저장소 분리 정책에 따라 별도 탭과 값이 다를 수 있습니다.
- IndexedDB 저장 완료 후에만 쓰기 성공을 반환합니다. 동시 쓰기·실패 후 재시도 단위 검사와 저장 직후 반복 새로고침 브라우저 검사를 배포 전에 실행합니다.

## 설정 공유 (설정 불러오기(web))

화면 맨 위 **설정 불러오기(web)**에서 다른 사람이 올린 설정을 차종별로 보고, 바뀌는 값을 미리 본 뒤 적용할 수 있습니다. 적용은 도구 → QR Restore와 같은 upstream 복원 API(`params_restore_preview` → `params_restore_json`)를 거칩니다. **JSON 받기**로 기기용 백업 파일도 받을 수 있습니다.

올리는 방법: `DEMO` → **내 설정 올리기** → 백업 JSON 선택(또는 지금 데모 설정) → 닉네임·차종·날짜·메모 입력 → **GitHub에 올리기**. 이슈 양식이 채워진 채로 열리고, **Create**를 누르면 봇(`share.yml`)이 확인합니다.

- 웹에서 편집할 수 있는 설정(카탈로그 + 디바이스 토글) 중 **기본값과 다른 값만** 저장합니다. 주행 기록, 시간대, 약관 동의, 차량 선택 같은 나머지 키는 버립니다.
- 범위를 벗어난 값은 빼고, 차종은 데모 차량 목록에 있어야 합니다.
- 통과하면 `shared/presets/<이슈 번호>.json`으로 커밋되고 데모가 다시 배포됩니다(1~3분). 이슈를 고치면 같은 항목이 갱신됩니다.
- 닉네임·차종·날짜·메모와 이슈를 올린 GitHub 계정이 공개됩니다.

## 할 수 있는 것 / 없는 것

| 동작함 | 기기가 있어야 함 (데모에서는 비어 있음) |
|---|---|
| 설정 탐색·검색·값 변경·기본값 | 주행 화면의 실시간 영상·HUD 값 |
| 도구 → 블루투스 리모컨 화면 (데모 어댑터: 검색·페어링·확인 창·매핑 저장·키 시험 모드·B1 등록·켜기/끄기) | 실제 블루투스 연결, 리모컨 버튼 입력 |
| 차량 선택 (opendbc 차량 목록) | 대시캠·화면녹화·로그 |
| 첫 설치 인트로 마법사 | 터미널 |
| 즐겨찾기·프로필·변경 이력 | git·재부팅 같은 기기 명령의 실제 효과 |
| 도구 → Backup / Restore (기기와 같은 JSON) | 차종별 인기값 (당근 서버 조회) |

## 개인정보

- 바꾼 값은 **이 브라우저의 IndexedDB에만** 저장됩니다. 화면 맨 위 가운데 `DEMO` → `데모 초기화`로 지울 수 있습니다.
- 데모 서버 안에서는 외부 네트워크(aiohttp, urllib, socket, subprocess)를 모두 막아 두었습니다.
- 외부로 나가는 요청은 GitHub Pages와 Pyodide 런타임(jsDelivr CDN)뿐입니다.

## 로컬 빌드

```bash
# upstream 체크아웃(웹 빌드 완료 상태)이 ./upstream 에 있다고 가정
pip install aiohttp numpy pycapnp
python tools/build_site.py --upstream upstream --out _site
python tools/smoke_backend.py _site/_demo/backend.zip
npm ci && npx playwright install chromium && node tests/e2e.mjs _site
python tools/serve.py 8765   # http://localhost:8765/Pilot_Demo/
```

## 구조

| 경로 | 역할 |
|---|---|
| `demo/boot.js` | 페이지 쪽. `/api/*`를 백엔드 Worker로 보내고, 루트 절대경로를 Pages 하위 경로로 바꾸며, 서버가 렌더링한 앱을 띄움 |
| `demo/backend-worker.js` | Pyodide Worker. upstream 서버 코드를 풀고, IndexedDB에 상태를 저장 |
| `demo/backend/demo_backend.py` | upstream 라우트를 등록하고 요청을 실제 핸들러로 전달. 기기 전용 모듈만 대체 |
| `demo/backend/demo_bluetooth.py` | 블루투스 화면용 데모 어댑터. upstream `Bluez` 클래스는 그대로 쓰고 D-Bus 호출만 메모리 속 장치 4개(Yiser-J6, BT Keyboard, Phone, Carrot-B1)로 응답. 정차·크루즈 해제 상태로 보고하며 차량 명령 경로는 없음 |
| `demo/backend/params_pyx.py` | `params_keys.h`를 읽는 순수 Python Params (타입·기본값·캐스팅 규칙은 `params_pyx.pyx`와 동일) |
| `tools/build_target.sh` | 경로 하나 빌드: 브랜치 tip sparse clone → 웹 빌드 → 사이트 조립 → 백엔드·브라우저 검사 |
| `tools/build_site.py` | 사이트 조립. 서버 패키지의 import 폐포만 `backend.zip`에 담고, 공유 스키마(`shared/schema.json`)를 만듦 |
| `demo/share.js` | 설정 불러오기(web) / 내 설정 올리기 화면 |
| `tools/share_settings.py` | 공유 봇의 검사기. 이슈 양식 → 프리셋 JSON |

## 크레딧

- Carrot Web / CarrotPilot: [ajouatom/openpilot](https://github.com/ajouatom/openpilot)
- openpilot: comma.ai, MIT License (사이트의 `LICENSE-openpilot.txt`)
- 오프라인 설정 데모라는 아이디어: [fullmetalsonic/webcarrot-offline-demo](https://github.com/fullmetalsonic/webcarrot-offline-demo)

공식 배포물이 아닙니다. 데모에서 만든 백업을 기기에 복원할 때는 내용을 직접 확인하세요.

---

**English** — An unofficial live demo of Carrot Web from `ajouatom/openpilot@joongyu01/carrot-wip-dev` (carrot-wip plus the owner's work), with `carrot-wip` itself under `/wip/`. The upstream web build runs unchanged, and the upstream aiohttp server runs in the browser via Pyodide, so every `/api/*` call is served by the real handler. The Bluetooth remote dialog runs against an in-memory demo adapter (no radio, no vehicle path). GitHub Actions rebuilds when a tracked branch moves (pushes to the owner's branch dispatch it; the 15-minute schedule is mostly dropped by GitHub), tests in Chromium, and deploys only when the tests pass. Values stay in your browser (IndexedDB), and outbound network is blocked inside the demo server.
