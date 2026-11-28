# Codex 작업 지침

Snapmaker U1을 LAN의 Moonraker를 통해 OrcaSlicer 2.5에 연결하는 단일 파일 Python 플러그인이다.

## 먼저 읽을 파일

1. [agent.md](agent.md)에서 코드 구조, 호스트 연동 규약, 변경 범위별 검증 방법을 확인한다.
2. [README.md](README.md)에서 현재 설치 절차와 지원 범위를 확인한다. 사용자 안내를 변경할 때는 [README.de.md](README.de.md)도 확인한다.
3. [u1_moonraker_agent.py](u1_moonraker_agent.py)에서 변경하려는 기능의 OrcaSlicer 진입점부터 Moonraker 호출 또는 U1 탭 응답까지 따라간다.

## 작업 규칙

- 사용자와는 한국어로 소통한다. 코드 식별자는 영어로 쓰고 U1 탭과 플러그인의 사용자용 문구는 한국어를 유지한다. 사용자에게 보이는 동작과 설치 절차가 바뀌면 영어·독일어 README의 관련 부분을 함께 갱신한다.
- Python 3.12 이상, 표준 라이브러리와 OrcaSlicer가 제공하는 `orca` 모듈, `u1_moonraker_agent.py` 단일 파일 설치 형태를 유지한다. 플러그인 버전을 변경할 때는 파일 상단 메타데이터와 `AGENT_VERSION`을 함께 맞춘다.
- 인쇄 옵션과 필라멘트 매핑을 전달하는 `server.files.start_local_print` 경로를 보존한다. G-code 업로드와 인쇄 시작은 별도 동작으로 취급한다.
- Device 탭에는 기존 단일 노즐 상태 형식을 사용한다. 네 개의 툴헤드는 U1 탭에 표시하고, 네 개의 필라멘트 슬롯은 한 AMS 단위로 전달한다.
- U1 탭은 캐시된 상태를 읽는다. 파일·네트워크 접근과 블로킹 작업은 기존 워커 경계를 지키고, 페이지 명령의 허용 목록과 온도·이동 제한을 유지한다.
- 로컬 검증에는 임시 G-code·3MF와 `orca`·Moonraker 모의를 사용한다. 실기 연결이나 프린터를 움직이는 명령은 사용자가 요청한 범위에서 검증한다. 결과에는 구문 검사, 모의 검증, OrcaSlicer·실기 검증의 수행 여부를 밝힌다.
- 작업 전에 Git 상태를 확인하고 기존 사용자 변경을 보존한다. 커밋·push·Plugin Hub 게시에는 사용자 요청 범위를 따른다.
