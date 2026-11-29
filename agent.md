# orca-snapmaker-u1-agent-ko 작업 지시서

## 목적과 설치 형태

OrcaSlicer의 프린터 프리셋에 설정된 `Print host`로 Snapmaker U1에 연결한다. 프린터 상태와 필라멘트 정보를 OrcaSlicer 형식으로 변환하고, 슬라이스된 작업의 전송 및 인쇄 시작을 처리한다. 별도 서버 설치나 빌드 없이 [u1_moonraker_agent.py](u1_moonraker_agent.py)를 로컬 플러그인으로 설치할 수 있다.

플러그인 목록의 이름은 `orca-snapmaker-u1-agent-ko`다. OrcaSlicer의 프린터 프리셋은 에이전트 ID `u1_moonraker`로 연결되며, 프리셋 선택 목록의 표시 이름은 `Snapmaker U1 (Moonraker)`다.

`U1Plugin.register_capabilities()`는 프린터 에이전트 `U1Agent`와 메인 창의 `U1Page`를 등록한다. 스레드 및 슬라이스 프로젝트 읽기 권한을 설치 시 요청하며, OrcaSlicer 2.5 alpha의 권한 API에는 `fs_read`만 전달하는 경로가 있다. 설치 절차와 기존 테스트 환경은 [README.md](README.md)에 있다.

## 코드에서 확인할 위치

| 기능 | 위치 |
| --- | --- |
| HTTP 요청, 파일 업로드, WebSocket JSON-RPC | `Moonraker`, `WebSocket` |
| 프리셋의 호스트 확인, 연결과 상태 폴링 | `preset_print_host()`, `U1Agent.connect_printer()`, `_connection_loop()` |
| Device 탭 상태와 AMS 형식 | `build_status()`, `build_trays()`, `build_ams()` |
| 필라멘트 목록, 동기화와 프리셋 배정 | `selected_filaments()`, `filament_catalog()`, `fetch_filament_info()`, `plan_slot_presets()` |
| 파일 이름 정규화, G-code 추출, 인쇄 옵션 | `remote_filename()`, `read_plate_gcode()`, `print_options()` |
| 파일 전송, 새 인쇄 및 저장된 파일 인쇄 | `U1Agent._upload_job()`, `start_send_gcode_to_sdcard()`, `start_local_print()`, `start_sdcard_print()` |
| OrcaSlicer 메시지, U1 탭 상태와 제어 | `U1Agent._handle()`, `page_state()`, `page_command()`, `PAGE_HTML`, `U1Page.on_message()` |

## 보존할 동작

### 연결과 상태

- Moonraker 기본 포트는 `7125`다. 호스트가 전달한 실제 키가 있을 때 `X-Api-Key`를 보내며, 빈 값과 OrcaSlicer용 자리 채움 값은 헤더에서 생략한다. 오류 메시지나 fixture에 실제 키를 넣지 않는다.
- 연결 상태는 백그라운드에서 조회하고 `push_status`로 전달한다. 상태 조회가 실패하면 U1 탭의 이전 상태와 카메라 정보를 지우고, 재연결 후 새 상태를 표시한다. `generation` 및 잠금이 이전 연결의 상태 반영을 막는다. 플러그인 해제 시 연결과 워커 풀을 정리한다.
- 표준 Device 탭은 현재 단일 노즐 상태를 받는다. 네 개의 툴헤드를 그 탭에 보고하면 기존 OrcaSlicer 2.5에서 충돌할 수 있다. U1 탭에서는 네 개를 모두 표시한다.
- 카메라에는 JPEG 스냅샷을 사용한다. 상대 카메라 URL은 프린터 웹 서버를 기준으로 해석하고, 작업 썸네일은 Moonraker의 파일 경로에서 가져온다.

### 필라멘트와 인쇄

- `print_task_config`의 필라멘트 슬롯은 0부터 세고 하나의 AMS로 전달한다. 프리셋 선택 API의 `slot_number`는 1부터 센다. 빈 슬롯을 건너뛰더라도 물리 슬롯과 프로젝트 슬롯의 대응을 보존한다.
- 자동 프리셋 배정은 `begin_update`를 제공하는 호스트에서 동작한다. OrcaSlicer 2.5 alpha에서는 슬롯 동기화를 유지한다. 배정 후보는 호환되며 재질 타입이 일치해야 하고, 프로젝트 슬롯의 현재 재질 타입이 다르면 배정을 건너뛴다. `begin_update`는 호스트의 변경 확인을 기다릴 수 있으므로 플러그인 워커에서 호출한다.
- 일반 G-code는 그대로 읽는다. 슬라이스된 3MF는 `Metadata/plate_<n>.gcode`를 사용하며 플레이트 번호는 1부터 센다. 지정된 플레이트가 없을 때 들어 있는 플레이트 G-code가 하나면 해당 파일을 사용한다.
- `/server/files/upload`에 G-code를 보내고, 인쇄 시작 시 업로드 응답의 경로를 사용한다. U1의 `server.files.start_local_print` JSON-RPC에 `bed_level`, `flow_calibrate`, `time_lapse_camera` 및 유효한 슬롯이 있을 때 `map_table`을 전달한다.
- 파일만 전송하는 진입점은 업로드 후 완료를 알린다. 같은 진입점의 `verify_job` 분기는 `/server/info`를 조회한다. 인쇄 시작 요청에는 업로드할 때 사용한 클라이언트를 쓴다. 업로드 실패, 연결 변경, 시작 전 취소가 감지되면 요청을 중단한다. 저장된 파일의 인쇄를 시작할 때도 취소를 확인한다.

### U1 탭과 프린터 제어

- U1 탭과 플러그인의 사용자용 메시지는 한국어로 표시한다. 프린터에서 받은 이름, 프리셋 이름과 오류 세부 정보는 원문으로 표시한다.
- 프리셋 지정 결과는 물리 슬롯에 표시하며, 빈 슬롯을 생략한 프로젝트의 1부터 시작하는 번호와 구분한다. 스풀이나 연결이 바뀌면 이전 결과를 지운다.
- 인쇄·일시 정지 중에는 작업을 카메라 위에 표시하고 수동 제어를 접는다. 축 이동과 압출·후퇴는 독립적인 거리 설정을 쓰며, 화면에 표시한 물리 툴헤드 번호와 거리대로 명령을 보낸다.
- 연결 워커가 없으면 현재 프리셋에서 주소와 에이전트를 확인한다. 연결을 시도한 뒤에는 캐시된 접속 대상과 마지막 실패 원인을 표시한다.
- `U1Page.on_message()`는 UI 스레드에서 캐시 상태를 읽어 응답한다. 명령 실행은 워커에 맡기며, 웹뷰의 입력은 `page_command()`의 허용 명령과 인자 검증을 거친다.
- 온도 상한, 허용 축·이동 거리, 허용 압출 거리, 인쇄 중 모션 차단 및 취소 재확인 동작을 유지한다. 검증에서는 가짜 클라이언트로 실제 전송될 요청과 거부된 입력을 확인한다.

## 개발과 검증

Git 저장소 루트에서 Python 3.12 이상으로 `.venv`를 만든다. 이 Windows 환경에서는 `python3.12 -m venv .venv`를 실행한다.

가상환경의 Python으로 플러그인 구문을 확인한다. 아래 구문 검사는 플러그인을 import하거나 파일을 생성하지 않는다.

```powershell
.\.venv\Scripts\python.exe -B -c "from pathlib import Path; path = Path('u1_moonraker_agent.py'); compile(path.read_bytes(), str(path), 'exec')"
git diff --check
```

| 변경 범위 | 검증 항목 |
| --- | --- |
| 파일 전송·인쇄 | 임시 3MF로 플레이트 선택을 확인한다. 가짜 Moonraker로 업로드 응답 경로, 인쇄 옵션, 슬롯 매핑, 실패·취소 시 시작 호출 여부를 확인한다. |
| 상태·필라멘트 | 샘플 응답으로 단일 노즐 상태, AMS 슬롯 순서와 빈 슬롯, 프리셋 타입 불일치, 배정 API가 없는 호스트를 확인한다. |
| 연결·권한 | 가짜 호스트와 클라이언트로 연결 확인, 해제, 권한 API 대체 경로를 확인한다. 실제 플러그인 로드와 권한 UI는 OrcaSlicer에서 확인한다. |
| U1 탭 | 모의 상태로 미연결·대기·인쇄 중 화면의 응답과 명령 제한을 확인한다. 웹뷰 표시와 카메라는 해당 호스트에서 확인한다. |

저장소에는 자동 테스트 러너가 없다. 호스트 밖에서 모듈을 실행해야 하는 검증에는 `orca` 스텁을 사용하고 검증 결과에 환경을 명시한다. 기기 로그를 확인할 때는 `[u1_moonraker]` 접두사를 사용한다. macOS 로그 위치는 [README.md](README.md)에 있다.
