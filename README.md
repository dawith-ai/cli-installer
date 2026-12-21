# CLI Installer - AI Developer Setup

새 Windows 또는 macOS 컴퓨터에서 AI 코딩 개발 환경을 빠르게 구성하기 위한 설치 도구입니다.

터미널 사용이 익숙하지 않은 사용자도 한 줄 명령어 실행만으로 개발 환경과 AI CLI 도구를 설치할 수 있도록 구성했습니다.

지원하는 AI CLI:

- Claude Code
- OpenAI Codex
- Gemini CLI


---

# 💬 가장 쉬운 방법: 앱을 깔고 말로 부탁하기

이제 명령어를 외울 필요가 없습니다. 앱을 하나 깔고 한국어로 부탁하면 됩니다.

1. 앱을 내려받아 로그인합니다. 하나만 고르세요.
   - [Claude 데스크톱 앱](https://code.claude.com/docs/en/desktop-quickstart): 앱의 **Code** 탭에서 씁니다. 유료 요금제가 필요합니다.
   - [ChatGPT 데스크톱 앱](https://developers.openai.com/codex/app): ChatGPT 계정으로 로그인합니다.
2. 바탕화면에 빈 폴더를 하나 만들고 앱에서 엽니다.
3. 아래 문장을 붙여넣습니다.

```text
나는 코딩을 모르는 사람이야. 이 컴퓨터에서 간단한 웹 화면을 만들 수 있게 준비해 줘.
먼저 무엇이 이미 깔려 있는지 확인하고, 더 필요한 것이 있으면 이유를 쉬운 말로 설명해 줘.
설치하거나 지우기 전에는 꼭 나에게 물어봐. 끝나면 잘 됐는지 직접 확인해서 알려 줘.
```

막히면 화면을 캡처해 붙이고 이렇게 말하세요.

```text
이 화면에서 멈췄어. 무슨 뜻인지 쉬운 말로 알려 주고, 내가 눌러야 할 것만 순서대로 말해 줘.
```

비밀번호와 API 키는 채팅에 붙여넣지 마세요.

아래부터는 터미널에서 쓰는 CLI를 한 번에 설치하고 싶은 분을 위한 안내입니다.


---

# ✨ Features

CLI Installer는 운영체제에 맞춰 필요한 개발 환경을 자동으로 구성합니다.


## Windows

자동 설치:

- Git
- Node.js LTS
- npm
- AI CLI 도구
- (필요 시) PowerShell 실행 정책 자동 설정


## macOS

자동 설치:

- Homebrew
- Node.js
- Python
- Git
- Visual Studio Code
- AI CLI 도구


설치 과정에서 원하는 AI CLI를 직접 선택할 수 있습니다.


지원 방식:

- Claude Code 단독 설치
- OpenAI Codex 단독 설치
- Gemini CLI 단독 설치
- 여러 개 동시 설치
- 전체 설치


---

# 🙏 참고 및 출처 (Credits)

이 프로젝트는 아래 오픈소스 프로젝트의 설치 구조와 아이디어를 참고하여 제작되었습니다.


## Windows 참고

https://github.com/jikime/oneshot-installer-for-window


Windows 환경에서 개발 도구를 자동 설치하는 방식과 설치 흐름을 참고했습니다.


## macOS 참고

https://github.com/jikime/oneshot-installer-for-mac


macOS 환경에서 Homebrew 기반으로 개발 환경을 구성하는 방식을 참고했습니다.


원본 프로젝트를 공유해주신
앤써니(Anthony Kim / jikime)님께 감사드립니다.


본 프로젝트는 위 프로젝트의 구조와 아이디어를 참고하여:

- Claude Code
- OpenAI Codex
- Gemini CLI

를 하나의 설치 과정으로 구성하고 Windows와 macOS 환경에서 쉽게 사용할 수 있도록 확장했습니다.


---

# 🚀 Windows 설치


## 처음 설치하기


Windows PowerShell을 실행합니다.

### PowerShell 여는 법

다음 중 편한 방법을 사용하세요.

- **단축키**: `Win + X` 를 누른 뒤 **"Windows PowerShell"** 또는 **"터미널"** 선택
- **검색으로 열기**: `Win` 키를 누르고 `PowerShell` 입력 → Enter
- **실행 창으로 열기**: `Win + R` → `powershell` 입력 → Enter
- **탐색기 경로**: `시작 메뉴` → `Windows PowerShell` 폴더 안에서 실행


아래 명령어를 그대로 붙여넣습니다.


```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; iex ((New-Object Net.WebClient).DownloadString('https://raw.githubusercontent.com/dawith-ai/cli-installer/main/install.ps1'))
```

> ⚠️ **설치가 끝나면 새 PowerShell 창이 자동으로 하나 열립니다. `claude`, `codex`, `gemini` 같은 명령어는 반드시 그 새 창에서 실행해주세요.**
> 원래 쓰던 창(설치를 실행한 창)에서 바로 입력하면 `claude : 용어가 cmdlet, 함수... 이름으로 인식되지 않습니다` 오류가 나는데, 이는 정상적인 현상입니다 (Windows가 실행 중인 창의 PATH를 자동으로 갱신하지 않기 때문입니다). 원래 창은 닫으셔도 됩니다.


설치가 시작되면:

1. Git 설치
2. Node.js 설치
3. AI CLI 선택 화면 표시
4. 선택한 AI CLI 설치
5. 새 PowerShell 창 자동 실행


순서로 진행됩니다.


예:


```
설치할 AI CLI를 선택하세요.

[1] Claude Code
[2] OpenAI Codex
[3] Gemini CLI
[4] 전체 설치

선택 (예: 1,2):
```


여러 개를 설치하려면 쉼표로 입력합니다.


예:

```
1,2
```


결과:

- Claude Code 설치
- OpenAI Codex 설치


---

# 🍎 macOS 설치


터미널을 실행합니다.

### 터미널 여는 법

다음 중 편한 방법을 사용하세요.

- **단축키(Spotlight)**: `Cmd + Space` → `터미널` 또는 `Terminal` 입력 → Enter
- **Finder 경로**: `Finder` → `응용 프로그램(Applications)` → `유틸리티(Utilities)` → `터미널(Terminal)`
- **Launchpad**: `Launchpad` 실행 → `기타(Other)` 폴더 → `터미널`


아래 명령어를 실행합니다.


```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/dawith-ai/cli-installer/main/macos/install.sh)"
```


설치 과정:

1. Homebrew 확인
2. 개발 도구 설치
3. AI CLI 선택
4. 선택한 CLI 설치


선택 화면:


```
설치할 AI CLI를 선택하세요.

[1] Claude Code
[2] OpenAI Codex
[3] Gemini CLI
[4] 전체 설치

선택 (예: 1,2):
```


---

# 🛠 설치 후 사용


설치가 완료되면 (Windows는 자동으로 열린 새 창에서, macOS는 새 터미널 탭에서) 아래 명령어를 바로 사용할 수 있습니다.


## Claude Code

```bash
claude
```


## OpenAI Codex

```bash
codex
```


## Gemini CLI

```bash
gemini
```


처음 실행 시 각 서비스 로그인 과정이 진행될 수 있습니다.


---

# 🗑 설치 제거


## Windows AI CLI만 제거


PowerShell에서 실행:


```powershell
powershell -ExecutionPolicy Bypass -Command "if(Get-Command npm.cmd -ErrorAction SilentlyContinue){npm.cmd uninstall -g @anthropic-ai/claude-code @openai/codex @google/gemini-cli}"
```


---

# Windows 전체 제거


PowerShell에서 실행:


```powershell
powershell -ExecutionPolicy Bypass -Command "if(Get-Command npm.cmd -ErrorAction SilentlyContinue){npm.cmd uninstall -g @anthropic-ai/claude-code @openai/codex @google/gemini-cli}; winget uninstall OpenJS.NodeJS.LTS --silent; winget uninstall Git.Git --silent; winget uninstall Microsoft.VisualStudioCode --silent"
```


제거 대상:

- Claude Code
- OpenAI Codex
- Gemini CLI
- Node.js
- Git
- Visual Studio Code


---

# macOS AI CLI만 제거


터미널에서 실행:


```bash
npm uninstall -g @anthropic-ai/claude-code @openai/codex @google/gemini-cli
```


---

# macOS 전체 제거


터미널에서 실행:


```bash
bash -c 'command -v npm >/dev/null && npm uninstall -g @anthropic-ai/claude-code @openai/codex @google/gemini-cli; command -v brew >/dev/null && brew uninstall node python git && brew uninstall --cask visual-studio-code'
```


제거 대상:

- Claude Code
- OpenAI Codex
- Gemini CLI
- Node.js
- Python
- Git
- Visual Studio Code


---

# 🧪 로컬에서 실행하기


저장소 다운로드:


```bash
git clone https://github.com/dawith-ai/cli-installer.git

cd cli-installer
```


## Windows


PowerShell:


```powershell
.\install.ps1
```


## macOS


Terminal:


```bash
bash ./macos/install.sh
```


---

# 📁 프로젝트 구조


```
cli-installer

├── install.ps1
│   Windows 한 줄 설치 진입점
│
├── windows
│   └── install.ps1
│       Windows 설치 스크립트
│
├── macos
│   └── install.sh
│       macOS 설치 스크립트
│
└── README.md
```


---

# 🔐 보안 안내


CLI Installer는 GitHub에서 설치 스크립트를 받아 실행하는 방식입니다.


실행 전에 저장소 코드를 확인하는 것을 권장합니다.


로컬 실행:


```bash
git clone https://github.com/dawith-ai/cli-installer.git

cd cli-installer
```


직접 코드를 확인한 뒤 실행할 수 있습니다.


---

# ➕ 새로운 AI CLI 추가하기


새로운 AI CLI를 추가하려면:


1. npm 패키지 확인
2. Windows 설치 코드 추가
3. macOS 설치 코드 추가
4. 선택 메뉴 항목 추가


동일한 구조로 새로운 AI 개발 도구를 쉽게 확장할 수 있습니다.


---

# 🎯 프로젝트 목적


AI 코딩 도구를 처음 사용하는 사용자가:


- 개발 환경 설정
- Node.js 설치
- Git 설치
- CLI 설치
- 초기 설정


과정을 반복하지 않고,


새로운 컴퓨터에서도 빠르게 AI 개발 환경을 구성할 수 있도록 만드는 것이 목표입니다.

## ❓ 문제 해결 (Troubleshooting)

### 설치 직후 `claude`(또는 codex, gemini)가 "인식되지 않는 명령어"라고 나와요

**정상적인 현상입니다.** 설치를 실행한 창(터미널)은 설치 전의 PATH 정보를 그대로 갖고 있어서, 새로 설치된 명령어를 바로 인식하지 못합니다.

✅ Windows: 설치가 끝나면 새 PowerShell 창이 자동으로 열립니다. **그 새 창에서** 명령어를 실행해주세요. 기존 창은 닫으셔도 됩니다.
✅ macOS: 새 터미널 탭/창을 열어서 다시 실행해주세요.

### Windows에서 `claude`(또는 codex, gemini) 실행 시 "이 시스템에서 스크립트를 실행할 수 없으므로..." 오류가 나요

최신 설치 스크립트는 실행 정책을 자동으로 설정하므로 보통 발생하지 않지만, 혹시 발생한다면 PowerShell에서 아래 명령어를 한 번만 입력해주세요.

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

`Y`를 입력해 확인한 뒤, 다시 명령어를 실행해주세요.

### 설치 중 노란색 메시지가 보여요

같은 노란색/초록색 메시지는 오류가 아니라 **이미 설치된 도구를 건너뛴다는 정상 안내**입니다.

### winget을 찾을 수 없다는 메시지가 떠요
Windows에 `winget`(앱 설치 관리자)이 없는 경우입니다. Microsoft Store에서 **"앱 설치 관리자(App Installer)"**를 설치한 뒤 스크립트를 다시 실행해주세요.

### npm을 찾을 수 없다는 메시지가 떠요
Node.js 설치 직후 현재 터미널에 PATH가 아직 반영되지 않은 경우입니다. **새 터미널(PowerShell/Terminal)을 열어** 스크립트를 다시 실행해주세요.

### 빨간색 글씨의 오류가 보여요
정상적인 설치 과정에서는 빨간색 오류가 나타나지 않도록 스크립트가 구성되어 있습니다. 만약 빨간 오류가 보인다면 네트워크 문제이거나 예상치 못한 상황이니, 오류 메시지 전체를 캡처해 [이슈](https://github.com/dawith-ai/cli-installer/issues)로 남겨주세요.


---

# License

MIT License
