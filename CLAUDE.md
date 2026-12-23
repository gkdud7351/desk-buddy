# DeskBuddy

바탕화면 하단을 돌아다니는 캐릭터로 친구와 대화하는 Windows 데스크톱 메신저.
취업 포트폴리오용 사이드 프로젝트이고, 개발자(엄하영, 신입 프론트엔드)가 풀스택과 AI 활용 경험을 보여주는 것이 목표다.

전체 기획, 결정, 일정, 진행 상황은 `docs/plan.md` 에 있다. 작업을 시작하기 전에 먼저 읽는다.

## 제품의 핵심 (가장 중요)

- 핵심 기능은 **친구와 대화하기**와 **친구와 만나기(서로의 화면에 상대 캐릭터가 나타남)** 다.
- AI는 이 핵심 기능을 **편하게 해주는 데만** 쓴다.
- **캐릭터 자체를 AI화하지 않는다.** AI가 성격을 만들거나, 혼자 대사를 생성하거나, 사용자 대신 대답하는 기능은 만들지 않는다.
- 사용자에게 보이는 이름은 `DeskBuddy`, 코드·폴더·패키지 이름은 `desk-buddy`.

## 구조

pnpm 모노레포.

- `apps/desktop`: Electron + React + TypeScript (electron-vite)
  - `src/main`: 메인 프로세스. 투명·항상 위 무대 창, 처음 실행 창, 설정 창, 트레이, 프로필 저장
  - `src/preload`: 렌더러에 열어줄 기능만 고르는 다리 (`window.desk`). 타입은 `preload/api.ts`
  - `src/renderer`: React. 창마다 주소 해시로 화면을 고른다 (`#/overlay`, `#/onboarding`, `#/settings`)
- `apps/server`: NestJS + Socket.IO
- `packages/shared`: 앱과 서버가 같이 쓰는 이벤트 타입. **타입만** 둔다 (`import type` 으로만 사용)

## 명령어

```bash
pnpm install
pnpm dev:server     # 서버 (localhost:3000)
pnpm dev:desktop    # 앱
pnpm dev:friend     # 한 PC에서 두 번째 앱 (DESKBUDDY_PROFILE=friend, 프로필 폴더 분리)
pnpm typecheck      # 전체 타입 검사
pnpm test           # 서버 통합 테스트 (node:test)
```

작업을 끝내기 전에 `pnpm typecheck` 와 `pnpm test` 를 통과시킨다.

## 코드 규칙

- TypeScript strict. `any` 쓰지 않는다.
- 주석과 UI 문구는 한국어. 주석은 "무엇"보다 "왜"를 쓴다. 개발자가 코드를 읽고 면접에서 설명할 수 있어야 한다.
- 렌더러에 Node·Electron 기능을 직접 열지 않는다. 필요한 기능은 `preload/api.ts` 에 타입을 추가하고 `ipcMain` 에서 처리한다. 메인은 렌더러가 보낸 값을 다시 검사한다.
- 앱 ↔ 서버 이벤트를 바꿀 때는 `packages/shared` 의 타입부터 바꾼다. 서버는 클라이언트 값을 믿지 않고 다시 검사한다.
- 매 프레임 바뀌는 값(캐릭터 위치 등)은 React state 가 아니라 ref 와 DOM 직접 조작으로 처리한다.
- 비밀값(API 키 등)은 서버의 `.env` 에만 둔다. 앱 코드에 넣지 않는다.
- 패키지 관리자는 pnpm 만 쓴다.

## 기록 습관

- 막힌 문제와 해결은 `docs/troubleshooting.md` 에 한 줄씩 추가한다 (최신이 위).
- AI에게 맡긴 일, AI가 틀린 것, 검증한 방법은 `docs/ai-log.md` 에 한 줄씩 추가한다.
- 기술 결정을 바꾸거나 새로 하면 `docs/plan.md` 의 결정 기록에 추가한다.
- 커밋 메시지: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:` 접두어 + 한국어 설명.
