# Remote MCP Control — Public Downloads

[한국어](#한국어) · [English](#english)

## 한국어

이 저장소는 Remote MCP Control의 **배포 파일 전용** 공개 저장소입니다. 애플리케이션 소스 코드는 포함하지 않습니다.

[최신 릴리스 다운로드](https://github.com/gugu9999gu/PC-CONTROL-MCP-RELEASES/releases/latest)

릴리스에서 필요한 파일을 선택하세요.

- `Remote-MCP-Control-Setup-<version>-x64.exe` — Windows 설치 프로그램
- `Remote-MCP-Control-Portable-<version>-x64.exe` — 설치 없이 실행하는 Windows 포터블
- `Remote-MCP-Mobile-Android-v<version>.apk` — Android 동반 앱
- `SHA256SUMS.txt` — 다운로드 무결성 확인

PowerShell에서 Windows 파일을 확인하려면:

```powershell
Get-FileHash -Algorithm SHA256 .\Remote-MCP-Control-*.exe
```

출력값이 같은 릴리스의 `SHA256SUMS.txt`와 정확히 일치하지 않으면 실행하지 마세요. 현재 Windows 패키지는 Authenticode 상용 코드서명이 없어 SmartScreen의 알 수 없는 게시자 경고가 표시될 수 있습니다.

## English

This is the **public binary-distribution repository** for Remote MCP Control. It does not contain the application source code.

[Download the latest release](https://github.com/gugu9999gu/PC-CONTROL-MCP-RELEASES/releases/latest)

Choose the asset you need:

- `Remote-MCP-Control-Setup-<version>-x64.exe` — Windows installer
- `Remote-MCP-Control-Portable-<version>-x64.exe` — no-install Windows portable
- `Remote-MCP-Mobile-Android-v<version>.apk` — Android companion
- `SHA256SUMS.txt` — integrity checksums

Verify Windows downloads in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\Remote-MCP-Control-*.exe
```

Do not run a file unless its digest exactly matches `SHA256SUMS.txt` from the same release. The Windows packages are not currently Authenticode-signed, so SmartScreen may show an unknown-publisher warning.

GitHub automatically offers a source archive for the tiny distribution-repository metadata. That archive contains only this download guide, not the Remote MCP Control application source.
