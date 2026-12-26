# FLYHIGH Drone GCS

**교육용 드론 관제 프로그램을 단독 개발해 비행 전에 복귀 후 예상 배터리 잔량을 점검하도록 했습니다.**

MAVLink 상태를 화면에 표시하고 예상 잔량이 교육용 기준에 못 미치면 명령을 차단했습니다. 명령과 기체 상태는 CSV로 기록했습니다. 원본은 ArduPilot SITL에서 시험했습니다.

[모의 비행](https://project-lab.wjddn5829.chatgpt.site/#flight) · [핵심 코드](flyhigh_gcs.py#L3437-L3551) · [전체 포트폴리오](https://github.com/a77315829-byte/ai-engineer-portfolio)

> 웹에서는 비행 상태를 모의 계산합니다. 실제 기체나 SITL에 연결하지 않습니다.

2026 | 개인 프로젝트 · 단독 개발 | 관제 화면 · 복귀 잔량 점검 · 실습 기록  
`Python · Tkinter · pymavlink · ArduPilot SITL · Ollama · CSV`

![코드를 기준으로 정리한 처리 흐름](docs/portfolio/architecture.png)

[구성도 SVG 원본](docs/portfolio/architecture.svg)

## 본인 기여

프로그램 기획·화면·MAVLink 통신·실습 안내·AI 보조 기능을 단독 개발했습니다. 실제 기체 대신 SITL을 사용하는 교육 프로그램입니다.

## 기술 구조

| 구성 | 구현 내용 |
|---|---|
| 통신과 상태 표현 | HEARTBEAT, GLOBAL_POSITION_INT, ATTITUDE 등의 MAVLink 메시지를 수신해 모드·고도·GPS·자세·배터리를 HUD에 표시합니다. |
| 자연어와 계산의 분리 | AI Route Assist는 요청 의도를 해석하고 샘플 건물·목표 지점 조건으로 후보 고도를 비교합니다. LLM 연결 실패 시 규칙 기반 의도 분석으로 계속 동작합니다. |
| 교육용 비행 계획 점검 | Battery Safe는 목표 이동과 HOME 복귀 거리를 바탕으로 교육용 여유를 추정합니다. 추천값과 실제 명령 실행을 화면에서 확인하도록 구성했습니다. |
| 동작 이력과 복기 | 시뮬레이터 실행·연결, ARM·이륙·이동·복귀 절차를 안내하고 조작 이벤트와 당시 기체 상태를 CSV로 저장합니다. |

## 구현 결과와 확인 범위

관제 조작·상태 관찰·명령 해설·실습 이력을 묶은 데스크톱 도구를 구현했습니다. 프로그램 저작권 제C-2026-031893호를 등록했습니다.

실제 기체 운용, 최적 경로 보장, 배터리 안전 인증을 검증한 프로젝트가 아닙니다. AUTO 모드 선택과 실제 미션 작성·업로드 기능은 구분합니다.

## 코드와 실행

[전체 프로그램](flyhigh_gcs.py)

ArduPilot SITL 실행 파일과 DLL은 별도로 준비해야 합니다. 준비·실행·명령별 조건은 [기술 문서](README_DETAILS.md)를 참고합니다.
