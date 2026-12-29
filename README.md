<p align="center">
  <img src="assets/branding/app-icon-v1/icon-256.png" alt="Nope icon" width="128" height="128" />
</p>

# Nope.exe

Windows용 규칙 기반 창 자동 닫기(또는 최소화/숨김/프로세스 종료) 유틸리티입니다. 특정 프로그램 하드코딩 없이 `rules.json` 설정으로 동작합니다.

## 주요 기능

- 주기적 최상위 창 탐색 (`EnumWindows`)
- 규칙 기반 매칭 (AND 결합, 빈 조건 무시)
  - `processNameExact`
  - `processPathExact`
- 액션
  - `Close` (기본, `SendMessageTimeout` + `WM_CLOSE`)
  - `Minimize`
  - `Hide`
  - `KillProcess` (강제 종료)
- 안전장치
  - 창+규칙 단위 쿨다운 (`cooldownSeconds`)
  - 처리 로그 기록
- 로깅
  - `logs/app.log` 롤링 (기본 5MB, 최대 5개)
  - `--console`에서 표준출력 로그 동시 출력
- 실행 모드
  - 기본: 트레이 앱 (NotifyIcon)
  - `--console`: 콘솔 모드
  - `--headless`: 트레이 없이 백그라운드 모드
- 시작 프로그램 등록
  - `--install-startup` / `--uninstall-startup` (작업 스케줄러 사용)

## 빌드

```bash
dotnet build -c Release
```

## 실행

기본(트레이):

```bash
dotnet run -c Release
```

콘솔 모드:

```bash
dotnet run -c Release -- --console
```

헤드리스 모드:

```bash
dotnet run -c Release -- --headless
```

로그온 시 자동 시작 등록:

```bash
dotnet run -c Release -- --install-startup
```

자동 시작 등록 해제:

```bash
dotnet run -c Release -- --uninstall-startup
```

> 정책/환경에 따라 작업 스케줄러 명령은 관리자 권한이 필요할 수 있습니다.

## 트레이 메뉴

- 일시정지/재개
- 로그 보기
- 설정 열기 (내장 설정 UI, JSON 파일 저장)
- 종료

## 설정 편집

트레이 메뉴의 **설정 열기**를 누르면 규칙 편집 UI가 열립니다.

- 공통 설정: `pollIntervalMs`, `cooldownSeconds`
- 규칙 행별 편집: enabled, 조건(match), action, timeout
- 규칙 삭제: 행 선택 후 **선택 규칙 삭제** 버튼
- 빠른 설정: 규칙 행 선택 후 **프로세스 파일 선택** 버튼으로 exe를 고르면 `processNameExact`/`processPathExact` 자동 입력
- **적용/저장** 시 현재 실행 중 설정에 반영되고 `rules.json`에 저장됩니다.

## 설정 파일 (`rules.json`)

실행 폴더 기준 `rules.json`을 사용하며, UI로 편집한 내용이 그대로 반영됩니다.

- 모든 조건은 AND
- 비어있는 조건은 무시

기본 `rules.json`은 빈 규칙 목록으로 생성되며, 설정창에서 원하는 규칙을 추가해 사용하세요.


## Windows 설치 마법사

[Releases](https://github.com/leesh0829/Nope.exe/releases)에서 **Nope-1.0.2-Setup.exe**를 내려받아 실행하세요. 설치 경로를 선택하면 시작 메뉴·바탕화면 바로가기와 Windows 앱 제거 항목이 등록됩니다. 기본 경로는 `%LOCALAPPDATA%\Programs\Nope`입니다.

기존 앱은 정상 종료한 뒤 같은 설치 경로에 업데이트하세요. 재설치·제거는 설정과 사용자 데이터를 지우지 않습니다. 함께 있는 `Nope.exe`와 `update-windows.json`은 기존 자동 업데이트 호환용이며, 처음 설치할 때는 **Setup.exe**를 선택하세요.
