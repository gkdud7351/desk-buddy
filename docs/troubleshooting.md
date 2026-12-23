# 트러블슈팅 로그

막힐 때마다 한 줄씩. 최신이 위. 원인을 모르고 우회했다면 그렇게 적는다.

| 날짜 | 증상 | 원인 | 해결 |
| --- | --- | --- | --- |
| 2026-12-23 | `pnpm dev:desktop` 실행 시 `Error: Electron uninstall` | pnpm 이 보안상 설치 스크립트를 막아 Electron 실행 파일(electron.exe)을 받지 않음 | `pnpm rebuild electron` |
| 2026-12-23 | `pnpm` 명령을 찾을 수 없음 (다른 프로젝트에선 썼는데) | Node 를 v26 으로 올리면서 pnpm 을 연결해 주던 Corepack 이 빠짐 | `npm install -g pnpm@12` |
| | 열린 입력창을 캐릭터 클릭으로 닫으면 곧바로 다시 열림 | pointerdown 에서 입력창 blur 로 먼저 닫히고, pointerup 이 "닫혀 있음"을 보고 다시 엶 | pointerdown 시점의 열림 여부를 기억해 pointerup 에서 사용 (`Buddy.tsx`) |
| | (예방) 한글 입력 후 Enter 시 마지막 글자 중복 가능 | IME 조합 중에도 keydown 이 발생 | `isComposing` 이면 무시 |
