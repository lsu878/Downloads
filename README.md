# Windows 앱 다운로드

[전체 릴리스](https://github.com/lsu878/Downloads/releases)에서 앱별 설치 파일을 제공합니다. GitHub 계정이나 토큰 없이 받을 수 있습니다.

| 앱 | 다운로드 | 지원 환경 |
| --- | --- | --- |
| Orbit Explorer | [Explorer 릴리스](https://github.com/lsu878/Downloads/releases?q=explorer-v) | Windows 10 2004 이상 · Windows 11 x64 |

## Orbit Explorer 설치

1. `explorer-v`로 시작하는 릴리스에서 **OrbitExplorer-win-x64.zip**과 **SHA256SUMS.txt**를 받습니다. 0.x 버전은 미서명 시험판입니다.
2. PowerShell에서 `Get-FileHash .\OrbitExplorer-win-x64.zip`을 실행해 SHA-256이 같은 릴리스의 체크섬과 일치하는지 확인합니다.
3. ZIP을 새 폴더에 모두 풉니다. 설치하려면 **OrbitExplorer.msi**를, 포터블로 사용하려면 **OrbitExplorer.exe**를 실행합니다. 설치할 때는 압축을 푼 파일을 한 폴더에 유지하세요.

0.11.0 이하에서는 새 ZIP으로 한 번 직접 전환하세요. 0.12.0부터 **설정 → 업데이트 → 지금 확인**에서 새 버전을 받을 수 있습니다. 시험판을 받으려면 **시험판 포함**을 켜세요.

## 여러 앱의 업데이트

앱마다 태그 앞부분과 배포 파일명이 다릅니다. 원하는 앱의 릴리스를 선택하세요. GitHub가 자동으로 표시하는 Source code 압축 파일에는 이 저장소의 안내 문서만 있습니다.
