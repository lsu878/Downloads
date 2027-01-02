# Windows 앱 다운로드

[전체 릴리스](https://github.com/lsu878/Downloads/releases)에서 앱별 설치 파일을 제공합니다. GitHub 계정이나 토큰 없이 받을 수 있습니다.

| 앱 | 다운로드 | 지원 환경 |
| --- | --- | --- |
| Orbit Explorer | [0.18.0 시험판 ZIP](https://github.com/lsu878/Downloads/releases/download/explorer-v0.18.0/OrbitExplorer-win-x64.zip) · [Explorer 릴리스](https://github.com/lsu878/Downloads/releases?q=explorer-v) | Windows 10 2004 이상 · Windows 11 x64 |
| Orbit Devices | [1.2.0 ZIP](https://github.com/lsu878/Downloads/releases/download/devices-v1.2.0/OrbitDevices-win-x64.zip) · [Devices 릴리스](https://github.com/lsu878/Downloads/releases?q=devices-v) | Windows 11 x64 |

## Orbit Devices 설치

Orbit Devices는 주변기기의 배터리 잔량과 충전 기록을 확인하고 알림과 위젯을 설정하는 앱입니다.

1. 같은 버전의 **OrbitDevices-win-x64.zip**과 [SHA256SUMS.txt](https://github.com/lsu878/Downloads/releases/download/devices-v1.2.0/SHA256SUMS.txt)를 받습니다. Windows 코드 서명이 없는 포터블 앱입니다.
2. PowerShell에서 `Get-FileHash .\OrbitDevices-win-x64.zip`을 실행하고 SHA-256이 일치하는지 확인합니다.
3. 기존 Orbit을 트레이에서 종료합니다. 쓰기 가능한 폴더에 ZIP 전체를 풀고 **OrbitDevices.exe**를 실행합니다. 같은 Windows 계정의 설정, 장치 별칭과 배터리 기록을 유지합니다.

1.1.0 이하에서 GitHub 연결 없이 전환할 때는 이 ZIP을 한 번 직접 설치하세요. 1.2.0부터 **설정 → 업데이트 → 업데이트 확인**에서 로그인 없이 새 버전을 확인하고 설치할 수 있습니다.

## Orbit Explorer 설치

1. `explorer-v`로 시작하는 릴리스에서 **OrbitExplorer-win-x64.zip**과 **SHA256SUMS.txt**를 받습니다. 0.x 버전은 Windows 코드 서명이 없는 시험판입니다.
2. PowerShell에서 `Get-FileHash .\OrbitExplorer-win-x64.zip`을 실행해 SHA-256이 같은 릴리스의 체크섬과 일치하는지 확인합니다.
3. ZIP을 새 폴더에 모두 풉니다. 설치하려면 **OrbitExplorer.msi**를, 포터블로 사용하려면 **OrbitExplorer.exe**를 실행합니다. 설치할 때는 압축을 푼 파일을 한 폴더에 유지하세요.

0.11.0 이하에서는 새 ZIP으로 한 번 직접 전환하세요. 0.12.0부터 **설정 → 업데이트 → 지금 확인**에서 새 버전을 받을 수 있습니다. 시험판을 받으려면 **시험판 포함**을 켜세요.

## 업데이트 전자서명

Orbit Explorer 0.18.0부터 앱에 내장된 제품별 공개 키로 다음 업데이트를 검증합니다. 앱에서 `update.json`과 `update.json.sig`를 자동으로 확인하므로 두 파일을 직접 받을 필요는 없습니다. 구버전에서 이번 버전으로 전환할 때는 기존 SHA-256 검사를 사용합니다. Windows 코드 서명은 별도입니다.

## 여러 앱의 업데이트

앱마다 태그 앞부분과 배포 파일명이 다릅니다. 원하는 앱의 릴리스를 선택하세요. GitHub가 자동으로 표시하는 Source code 압축 파일에는 이 저장소의 안내 문서만 있습니다.
