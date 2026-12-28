<!-- readme-header:start -->

<p align="center">
  <img src="./assets/readme/logo.svg" width="112" alt="Server Ops">
</p>

<h1 align="center">Server Ops</h1>

<p align="center">
  <strong>에이전트가 SSH로 서버를 점검하고 승인된 배포와 유지 보수를 수행한 뒤 실제 결과를 확인합니다.</strong>
</p>

<p align="center">
  <a href="./README.md">中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> | <a href="./references/usage.md">문서</a> | <a href="./CONTRIBUTING.md">기여</a> | <a href="https://github.com/CheshireMew/server-ops/issues">피드백</a>
</p>

<p align="center">
  <a href="https://x.com/0xCheshire" title="X"><img src="https://img.shields.io/badge/X-%400xCheshire-000000?logo=x&amp;logoColor=white" alt="X：@0xCheshire"></a>
  <a href="https://t.me/CheshireBTC" title="Telegram"><img src="https://img.shields.io/badge/Telegram-CheshireBTC-26A5E4?logo=telegram&amp;logoColor=white" alt="Telegram：CheshireBTC"></a>
  <a href="https://blog.blacknico.com/" title="Blog"><img src="https://img.shields.io/badge/Blog-blog.blacknico.com-2E7D32?logo=rss&amp;logoColor=white" alt="블로그：blog.blacknico.com"></a>
  <a href="https://blacknico.com/" title="Homepage"><img src="https://img.shields.io/badge/Home-blacknico.com-1F6FEB?logo=googlechrome&amp;logoColor=white" alt="홈페이지：blacknico.com"></a>
</p>

<p align="center">
  <a href="https://github.com/CheshireMew/server-ops/stargazers"><img src="https://img.shields.io/github/stars/CheshireMew/server-ops?style=flat" alt="GitHub Stars"></a>
  <a href="https://github.com/CheshireMew/server-ops/forks"><img src="https://img.shields.io/github/forks/CheshireMew/server-ops?style=flat" alt="GitHub Forks"></a>
  <a href="https://github.com/CheshireMew/server-ops/blob/HEAD/LICENSE"><img src="https://img.shields.io/github/license/CheshireMew/server-ops?style=flat" alt="Repository License"></a>
</p>

<!-- readme-header:end -->

Server Ops는 외부 에이전트를 위한 서버 운영 스킬입니다. 서버와 프로젝트를 지정하면 에이전트가 SSH로 조사하고 허가된 작업을 실행한 뒤 서버의 실제 상태에 근거해 결과를 설명합니다. 계정은 로컬 도구가 저장하고 사용하므로 평소에는 서버 별칭만 알려 주면 됩니다.

## 에이전트에게 할 일을 바로 알려 주세요

[SKILL.md](./SKILL.md)를 불러오고 계정을 설정한 다음 이렇게 요청해 보세요.

```text
$server-ops로 prod의 운영 상태를 살피고 조치가 필요한 문제를 정리해 줘.
```

| 작업 | 요청 예시 | 결과 |
| --- | --- | --- |
| 서비스와 로그 조회 | prod의 nginx 상태와 최근 로그 50개를 보고 오류 원인을 판단해 줘. | 현재 상태, 관련 근거, 추가 확인 사항 |
| 프로젝트 배포 또는 업데이트 | prod에서 지정한 프로젝트의 버전, 설정, 실행 방식을 확인하고 업데이트 계획을 제시해 줘. | 승인할 구체적인 작업을 제시하고 승인 후 실행 및 실제 접속 경로 검증 |
| 설정 변경 또는 서비스 관리 | prod의 nginx 설정을 확인하고 수정 및 검증 방법을 설명해 줘. | 변경 범위와 영향을 설명하고 승인 후 적용 및 결과 확인 |

읽기 전용 조회와 요청 범위 안의 단순하고 위험 없는 작업은 매번 묻지 않고 진행합니다. 배포, 운영 설정 변경, 삭제, 설치, 재시작 등 위험이 있는 작업은 구체적인 대상과 범위에 대한 승인이 필요합니다. 승인 전에는 서버, 범위, 영향을 먼저 설명합니다. 이미 승인한 계획은 단계마다 다시 묻지 않고 완료합니다.

## 시작하기

현재 도구는 **Windows**에서 실행되며 **Python 3.10 이상, Paramiko, Tkinter**가 필요합니다. 원격 명령 예시는 Linux 기준이며 에이전트가 대상 서버에 맞게 실제 명령을 선택합니다.

### 1. 스킬 가져오기와 로드

```powershell
git clone https://github.com/CheshireMew/server-ops.git D:\Tools\agent-skills\server-ops
Set-Location D:\Tools\agent-skills\server-ops
$serverOpsRoot = (Get-Location).Path
```

호환 에이전트에서 이 디렉터리의 `SKILL.md`를 불러오세요. 설치와 로드 방식은 에이전트마다 다릅니다. PowerShell에서 도구를 직접 호출할 수도 있습니다.

### 2. 로컬 환경 설정

Paramiko와 Tkinter를 불러올 수 있는 Python을 선택하세요. 아래 도구 경로는 예시이므로 실제 위치에 맞게 수정하세요.

```powershell
& 'D:\Tools\Python310\python.exe' -m pip install paramiko
& 'D:\Tools\Python310\python.exe' -c 'import paramiko, tkinter'
New-Item -ItemType Directory -Path "$serverOpsRoot\.local" -Force | Out-Null
```

`.local/config.json`을 만들고 실제 Python 경로, SSH 호스트 키 기록 파일, 기본 서버 별칭을 입력합니다.

```json
{
  "version": 1,
  "python_executable": "D:/Tools/Python310/python.exe",
  "known_hosts": "D:/Tools/ssh/known_hosts",
  "default_server": "prod"
}
```

`known_hosts` 파일은 미리 존재해야 하며 검증한 대상 서버의 공개 키가 들어 있어야 합니다. 등록되지 않았거나 공개 키가 일치하지 않는 호스트에는 연결하지 않습니다. 첫 연결 전에 호스트 공개 키를 검증하고 기록해 두세요.

### 3. 계정 저장과 연결 확인

```powershell
& "$serverOpsRoot\server-ops.ps1" setup --server prod --host ssh.example.com
& "$serverOpsRoot\server-ops.ps1" status --server prod
& "$serverOpsRoot\server-ops.ps1" exec --server prod --command 'hostname; whoami; date -Is'
```

예시 주소를 실제 주소로 바꾸고 창에서 포트, 사용자 이름과 비밀번호를 입력하세요. `status`는 로컬 계정 저장 상태만 확인합니다. 마지막 명령에서 SSH 연결을 시작합니다. 반환된 `exit_code`가 `0`이고 `stdout`에 표시된 호스트, 사용자, 시간이 예상과 맞아야 연결이 검증된 것입니다.

이후에는 [서버 계정 입력 창 열기(.cmd)](./打开服务器账号填写窗口.cmd)를 더블 클릭해 기본 서버 계정을 편집할 수 있습니다. 기존 계정의 비밀번호를 비워 두면 원래 비밀번호를 유지합니다.

## 자주 쓰는 명령

모든 명령은 `server-ops.ps1`로 실행합니다. 아래 예시는 앞서 설정한 `$serverOpsRoot`를 사용합니다.

| 명령 | 용도 |
| --- | --- |
| `list` | 로컬에 저장한 서버 목록 조회 |
| `status --server prod` | 지정한 서버의 로컬 계정 정보 확인 |
| `setup --server prod --host ssh.example.com` | 계정 추가 또는 갱신 |
| `exec --server prod --command 'uptime'` | SSH로 명령 실행 |
| `exec --server prod --script <로컬_스크립트_경로>` | UTF-8 스크립트를 읽어 원격에서 내용 실행 |

`--server`를 생략하면 설정의 `default_server`를 사용합니다. 기본 제한 시간은 30초이며 `--timeout 60` 등으로 조정할 수 있습니다. 긴 스크립트는 이 스킬의 `.runs`에 두세요. 자세한 예시는 [연결 도구 사용법](./references/usage.md)을 참조하세요.

`list`, `status`, `exec`는 JSON을 반환합니다. 원격 실행 결과에는 에이전트나 스크립트가 후속 검사에 쓸 `server`, `host`, `username`, `exit_code`, `stdout`, `stderr`, `approval_provided`가 포함됩니다. 에이전트가 전체 명령이나 스크립트를 읽고 실제 영향으로 승인 필요 여부를 판단합니다. 도구는 명령 허용 목록으로 조회나 낯선 구문을 차단하지 않습니다. 읽기 전용이거나 위험 없는 작업은 `--user-approval`을 생략하고 위험이 있는 작업에는 이 옵션으로 실제 승인을 기록합니다. 도구 프로세스는 원격 종료 코드를 그대로 반환합니다. [작업 승인 안내](./SKILL.md#危险操作的用户授权)에서 기록 방법을 확인하세요.

시간 초과는 SSH 채널이 닫혔다는 뜻이며 원격 작업이 계속 실행 중일 수 있습니다. 중복 실행을 피하려면 먼저 서버 상태를 확인하세요.

## 파일 위치

| 위치 | 내용 |
| --- | --- |
| [SKILL.md](./SKILL.md) | 에이전트의 작업 방식, 승인 요건과 완료 기준 |
| [references/usage.md](./references/usage.md) | 설정, 전체 명령과 결과 설명 |
| `scripts/` | SSH 도구와 로컬 인터페이스 테스트 |
| `.local/` | 로컬 설정, 암호화된 계정과 서버 메모. Git에서 제외 |
| `.runs/` | 작업 스크립트, 진단 자료와 로그 사본. Git에서 제외 |

설정과 작업 디렉터리는 항상 스킬 위치를 기준으로 하므로 다른 폴더에서 호출해도 위치가 바뀌지 않습니다. 계정은 저장 당시의 Windows 사용자로 암호화됩니다. 컴퓨터나 Windows 계정을 바꾸면 다시 입력하세요. SSH 출력은 기본적으로 호출자에게만 반환합니다. 기록이 필요할 때 `.runs`에 저장하세요.

## 유지 관리 참여

수정과 검증 방법은 [기여 가이드](./CONTRIBUTING.md)를 참조하세요. 문제와 제안은 [Issues](https://github.com/CheshireMew/server-ops/issues)에 등록할 수 있습니다.

## 라이선스

**MPL-2.0**을 따릅니다. 적용 범위와 제3자 의존성은 [LICENSING.md](./LICENSING.md), 전문은 [LICENSE](./LICENSE)에 있습니다.
