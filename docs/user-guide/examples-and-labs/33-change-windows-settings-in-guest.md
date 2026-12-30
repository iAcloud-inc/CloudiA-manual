# Windows 인스턴스 안에서 설정 바꾸기

이 문서는 Windows 인스턴스를 만든 뒤 게스트 안에서 비밀번호와 컴퓨터 이름을 바꾸고, IP를 바꾼 뒤 확인하고, SSH 접속·도메인 가입·정품 인증을 설정하는 방법을 설명합니다.

Cloud:iA는 인스턴스를 처음 시작할 때 컴퓨터 이름·네트워크 설정·입력한 계정을 한 번 넣고, 그 뒤로는 게스트 설정을 바꾸지 않습니다. 편집 화면에서도 Windows 인스턴스의 계정·비밀번호·사용자 스크립트는 바꿀 수 없고 `Windows는 만든 뒤 바꿀 수 없습니다.` 안내가 표시됩니다. 만든 뒤의 설정은 게스트 안에서 직접 바꿉니다. IP는 예외로, 게스트가 아니라 인스턴스 편집에서 바꿉니다. 게스트에서 바꾼 값은 다시 시작하거나 Cloud:iA에서 편집해도 되돌아가지 않습니다.

## 사전 준비
- Windows 인스턴스가 `실행 중`이고 `그래픽 콘솔`이나 원격 데스크톱으로 접속할 수 있어야 함
- 관리자 그룹에 속한 계정으로 로그인할 수 있어야 함
- 관련 실습
  - [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기](./04-create-windows-instance-from-iso-and-open-console.md)
  - [원격 데스크톱(RDP)으로 Windows 인스턴스 접속하기](./26-access-windows-instance-with-rdp.md)
  - [Windows 인스턴스의 Administrator 계정 이름 바꾸기](./27-rename-windows-administrator-account.md)

## 개요
1. [관리자 권한 PowerShell 열기](#step-1)
2. [비밀번호 바꾸기](#step-2)
3. [컴퓨터 이름 바꾸기](#step-3)
4. [IP 바꾸기와 네트워크 인터페이스 추가](#step-4)
5. [숨은 네트워크 어댑터 정리](#step-5)
6. [SSH로 접속하기(OpenSSH 서버)](#step-6)
7. [도메인에 가입하기](#step-7)
8. [정품 인증하기](#step-8)

필요한 단계만 골라 진행합니다. 2단계부터는 1단계에서 연 창에서 실행합니다.

<a id="step-1"></a>
## 1단계: 관리자 권한 PowerShell 열기
**수행 계정/화면:** 관리자 계정 / `그래픽 콘솔` 또는 원격 데스크톱

이 문서의 명령은 따로 적지 않으면 **PowerShell**에서 실행합니다.

1. `Windows 키 + R`을 눌러 `실행` 창을 열고 `powershell`을 입력한 뒤 `Ctrl+Shift+Enter`를 누릅니다. `사용자 계정 컨트롤` 창이 나타나면 `예`를 누릅니다. Windows Server 2016은 이 키가 듣지 않으므로 시작 메뉴에서 `Windows PowerShell`을 마우스 오른쪽 버튼으로 눌러 `관리자 권한으로 실행`을 고릅니다.
2. 창 제목이 `관리자: Windows PowerShell`(영어판은 `Administrator: Windows PowerShell`)인지 확인합니다. `관리자:`로 시작하지 않으면 관리자 권한이 아니므로 창을 닫고 1번을 다시 합니다.
3. 프롬프트가 `PS C:\Users\<계정>>`처럼 `PS`로 시작하는지 확인합니다. `PS` 없이 `C:\Users\<계정>>`로 시작하면 명령 프롬프트(`cmd`)이므로 `powershell`을 입력해 바꿉니다.

> 참고
>
> Server Core는 바탕 화면이 없습니다. Windows Server 2019 이하는 로그인하면 열리는 명령 창에서 `powershell`을 입력합니다. Windows Server 2022부터는 `SConfig` 메뉴가 먼저 뜨므로 `15`(`Exit to command line (PowerShell)`)를 고르면 PowerShell이 열립니다. 게스트 도구는 명령 창에서 게스트 도구 CD의 `setup.cmd`를 실행해 설치합니다(예: `D:\setup.cmd`). 이 문서의 명령은 Server Core에서도 같습니다.

<a id="step-2"></a>
## 2단계: 비밀번호 바꾸기
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **PowerShell**

아래 명령은 새 비밀번호를 화면에 보이지 않게 입력받아 계정에 넣습니다. `<계정 이름>`은 `Get-LocalUser`로 확인한 이름으로 바꾸고, 따옴표는 그대로 둡니다.

```powershell
$pw = Read-Host -AsSecureString "New password"
Set-LocalUser -Name '<계정 이름>' -Password $pw
```

명령 프롬프트(`cmd`)에서는 아래 명령이 새 비밀번호를 두 번 묻습니다.

```cmd
net user "<계정 이름>" *
```

- 새 비밀번호는 Windows 암호 정책을 따릅니다. 정책에 맞지 않으면 바꾸지 않고 오류를 보입니다.
- 원격 데스크톱 연결에 비밀번호를 저장해 두었다면 새 비밀번호로 다시 저장합니다.
- 비밀번호를 잊어 로그인할 수 없으면 이 방법을 쓸 수 없습니다. Cloud:iA 관리자에게 복구를 요청합니다. 복구하는 동안 인스턴스를 정지하며, 받은 임시 비밀번호로 로그인한 뒤 위 방법으로 바로 바꿉니다.

<a id="step-3"></a>
## 3단계: 컴퓨터 이름 바꾸기
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **PowerShell**

```powershell
Rename-Computer -NewName <새 이름> -Restart
```

- 이름은 15자 이하의 영문·숫자·`-`로 정합니다.
- 도메인에 가입한 인스턴스는 `-DomainCredential '<도메인\계정>'`을 함께 넣습니다.
- Windows가 다시 시작된 뒤 적용됩니다.

<a id="step-4"></a>
## 4단계: IP 바꾸기와 네트워크 인터페이스 추가
**수행 계정/화면:** `project-owner` / Cloud:iA 웹, 관리자 계정 / `그래픽 콘솔`

네트워크 어댑터가 자동(DHCP)이면 Cloud:iA에서 바꾼 IP를 게스트가 받습니다. 새로 더한 VPC 인터페이스도 Windows 기본값이 자동(DHCP)이라 IP를 받습니다. 게스트에 고정 IP를 넣어 두었거나 호스트 망 인터페이스이면 게스트 안에서 IP를 맞춥니다.

1. Cloud:iA 웹에서 인스턴스를 편집해 네트워크 인터페이스를 더하거나 IP를 바꿉니다.
2. `그래픽 콘솔`에서 `ipconfig`를 실행해 IP가 인스턴스 상세 `네트워크 인터페이스` 탭의 IP와 같은지 봅니다. 같으면 여기서 마칩니다. 자동(DHCP) 어댑터의 IP가 다르면 `ipconfig /renew`를 실행하고 다시 확인합니다.
3. VPC 인터페이스에 예전 고정 IP가 남아 있고 앞으로 IP를 자동으로 받으려면 어댑터를 자동(DHCP)으로 되돌립니다. `Windows 키 + R`에서 `ncpa.cpl`을 실행하고 어댑터의 `속성 > 인터넷 프로토콜 버전 4(TCP/IPv4) > 속성`에서 `자동으로 IP 주소 받기`와 `자동으로 DNS 서버 주소 받기`를 고릅니다. 고정 IP를 계속 쓰려면 이 절차를 건너뛰고 4번을 합니다.
4. 고정 IP를 계속 쓰려는 어댑터나 호스트 망 인터페이스는 인스턴스를 `종료`했다가 다시 `실행`한 뒤 게스트 도구의 IP 설정 도구를 실행합니다. `재부팅`으로는 도구가 읽는 값이 바뀌지 않습니다. 사용법은 [IP 주소 직접 입력 — 방법 3](./04-create-windows-instance-from-iso-and-open-console.md#step-6-ip-tool)을 따릅니다. 원격 데스크톱으로 접속한 어댑터를 바꾸면 접속이 끊기므로 콘솔을 씁니다.

인스턴스를 종료할 수 없으면 4번 대신 [방법 1](./04-create-windows-instance-from-iso-and-open-console.md#step-6)로 직접 넣습니다.

새 어댑터 이름이 `이더넷 2`처럼 번호가 붙거나, IP를 넣을 때 다른 어댑터에 이미 할당된 주소라는 경고가 뜨면 [5단계](#step-5)를 먼저 합니다.

<a id="step-5"></a>
## 5단계: 숨은 네트워크 어댑터 정리
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **PowerShell** 또는 `장치 관리자`

인스턴스에서 뺀 네트워크 인터페이스는 Windows 안에 숨은 장치로 남고, 그 장치에 넣었던 고정 IP도 함께 남습니다. 같은 IP를 다른 어댑터에 넣으면 겹친다는 경고가 뜹니다. 쓰지 않는 숨은 어댑터를 지운 뒤 IP를 다시 확인합니다.

1. 숨은 네트워크 어댑터를 확인합니다. `Red Hat VirtIO Ethernet Adapter`로 시작하는 줄이 Cloud:iA 네트워크 인터페이스입니다.

   ```powershell
   Get-PnpDevice -Class Net | Where-Object Status -eq 'Unknown' | Format-Table FriendlyName, InstanceId -AutoSize
   ```

2. 지울 어댑터의 `InstanceId`를 넣어 지웁니다. 큰따옴표로 감쌉니다.

   ```powershell
   pnputil /remove-device "<InstanceId>"
   ```

   Windows Server 2016·2019는 `pnputil`에 이 옵션이 없습니다. `Windows 키 + R`에서 `devmgmt.msc`를 실행하고 `보기` > `숨겨진 장치 표시`(영어판 `View` > `Show hidden devices`)를 고른 뒤, `네트워크 어댑터`에 흐리게 보이는 어댑터를 마우스 오른쪽 버튼으로 눌러 `디바이스 제거`(영어판 `Uninstall device`)를 고릅니다.
3. [4단계](#step-4)대로 IP를 다시 확인합니다.

> 주의
>
> 흐리지 않게 보이는 어댑터는 지금 쓰는 어댑터입니다. 지우면 그 인터페이스의 통신이 끊깁니다.

<a id="step-6"></a>
## 6단계: SSH로 접속하기(OpenSSH 서버)
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **PowerShell**

Cloud:iA는 Windows 인스턴스에 SSH 키를 넣지 않습니다. 생성 화면의 `SSH 키` 칸도 막혀 있습니다. SSH로 접속하려면 게스트에 OpenSSH 서버를 설치하고 공개 키를 직접 넣습니다.

1. Windows 판에 맞게 OpenSSH 서버를 설치합니다.

   | Windows 판 | 설치 방법 |
   |---|---|
   | Windows Server 2025 | 이미 설치되어 있습니다. 2번으로 갑니다. |
   | Windows Server 2019·2022, Windows 10·11 | `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`을 실행합니다. Windows Update에서 받으므로 게스트가 인터넷에 나갈 수 있어야 합니다. |
   | Windows Server 2016, 인터넷에 나가지 못하는 게스트 | [Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH/releases)에서 `OpenSSH-Win64-v<버전>.msi`를 받아 설치합니다. 게스트로 옮기는 방법은 [Windows 인스턴스에서 파일 시스템 쓰기](../../project/vm/instance/instance.md#windows-file-system)의 WinFsp 설치 파일 옮기기와 같습니다. |

2. 서비스를 자동 시작으로 바꾸고 시작한 뒤, 방화벽 규칙과 네트워크 범주를 봅니다.

   ```powershell
   Set-Service -Name sshd -StartupType Automatic
   Start-Service sshd
   Get-NetFirewallRule -Name *OpenSSH*,sshd -ErrorAction SilentlyContinue | Format-Table Name, Enabled, Profile
   Get-NetConnectionProfile | Format-Table InterfaceAlias, NetworkCategory
   ```

   규칙이 없으면 22번 포트를 여는 규칙을 만듭니다. 이렇게 만든 규칙은 모든 네트워크 범주에 열립니다.

   ```powershell
   New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
   ```

   규칙이 있어도 `Profile`에 어댑터의 `NetworkCategory`가 없으면 접속이 막힙니다. Windows Server 2025는 규칙이 `Private`에만 열려 있고 Cloud:iA 네트워크 인터페이스는 보통 `Public`으로 잡힙니다. 이때는 규칙을 모든 범주에 엽니다.

   ```powershell
   Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any
   ```

3. Cloud:iA에서 인스턴스의 보안그룹에 TCP 22번 인바운드 규칙을 더합니다. VPC 밖에서 접속하려면 플로팅 IP도 연결합니다.
4. 공개 키를 넣습니다. 관리자 그룹에 속한 계정은 계정 폴더가 아니라 아래 파일 하나에서 키를 읽습니다. `<공개 키 한 줄>`은 `ssh-ed25519 AAAA... 이름`처럼 공개 키 파일(`.pub`)의 내용 한 줄입니다.

   ```powershell
   Add-Content -Path C:\ProgramData\ssh\administrators_authorized_keys -Value '<공개 키 한 줄>'
   icacls.exe C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F'
   ```

   `icacls`는 이 파일을 관리자 그룹과 `SYSTEM`만 읽게 합니다. 다른 사용자가 읽을 수 있으면 OpenSSH 서버가 키를 쓰지 않습니다. 관리자 그룹에 속하지 않은 계정은 `C:\Users\<계정>\.ssh\authorized_keys`에 키를 넣습니다.
5. 내 PC에서 접속합니다.

   ```bash
   ssh "<계정 이름>@<인스턴스 IP>"
   ```

### 확인
- 비밀번호를 묻지 않고 접속되고, 명령 프롬프트(`cmd`)가 열립니다.

<a id="step-7"></a>
## 7단계: 도메인에 가입하기
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **PowerShell**

> 중요
>
> 도메인에 가입할 인스턴스는 ISO로 새로 설치했거나 Sysprep으로 일반화한 이미지로 만듭니다. 복제하거나 Sysprep 없이 변환한 시작 템플릿으로 만든 인스턴스는 원본과 SID가 같고, Microsoft는 Sysprep하지 않고 복제한 Windows를 지원하지 않습니다. 이미지 준비는 [ISO로 설치한 Windows 인스턴스를 이미지로 만들기 전 준비하기](./19-prepare-windows-instance-for-golden-image.md)를 따릅니다.

1. DNS 서버를 도메인 컨트롤러 주소로 바꿉니다. `<어댑터 이름>`은 `Get-NetAdapter`로 확인합니다.

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias '<어댑터 이름>' -ServerAddresses <도메인 컨트롤러 IP>
   ```

   고정 IP를 쓰는 어댑터에서 게스트 도구의 IP 설정 도구를 다시 실행하면 DNS가 Cloud:iA에 지정한 값으로 바뀝니다. 도구를 실행한 뒤에는 DNS 서버를 다시 확인합니다. DHCP로 IP를 받는 어댑터는 도구가 건드리지 않으므로 여기서 바꾼 DNS가 남습니다.
2. 도메인에 가입합니다. 도메인 계정의 비밀번호를 묻는 창이 뜹니다. 컴퓨터 이름도 함께 바꾸려면 `-NewName <새 이름>`을 더합니다.

   ```powershell
   Add-Computer -DomainName <도메인 이름> -Credential '<도메인\계정>' -Restart
   ```

도메인 계정의 비밀번호는 `사용자 스크립트`에 넣지 않습니다. 처음 실행할 때 스크립트를 넣는 CD는 게스트의 모든 사용자가 읽을 수 있고, 스크립트 파일도 게스트에 남습니다.

### 확인
- 다시 시작한 뒤 아래 명령이 도메인 이름을 보입니다.

  ```powershell
  (Get-CimInstance Win32_ComputerSystem).Domain
  ```

<a id="step-8"></a>
## 8단계: 정품 인증하기
**수행 계정/화면:** 관리자 계정 / 관리자 권한 **명령 프롬프트(cmd)** 또는 **PowerShell**

Sysprep으로 일반화한 이미지로 만든 인스턴스는 정품 인증을 인스턴스마다 따로 합니다. `slmgr`는 명령 프롬프트(`cmd`)와 PowerShell 어디서나 같은 명령으로 실행합니다.

- KMS 서버로 인증할 때

  ```cmd
  slmgr /skms <KMS 서버 주소>:1688
  slmgr /ato
  ```

- 제품 키로 인증할 때

  ```cmd
  slmgr /ipk <제품 키>
  slmgr /ato
  ```

`slmgr`는 결과를 작은 창으로 띄웁니다. SSH로 접속해 창을 볼 수 없으면 앞에 `cscript //nologo C:\Windows\System32\slmgr.vbs`를 붙여 결과를 글자로 받습니다(예: `cscript //nologo C:\Windows\System32\slmgr.vbs /dlv`).

### 확인
- `slmgr /dlv` 결과의 `License Status`가 `Licensed`(한국어 Windows는 `라이선스 상태`가 `사용 허가됨`)이면 인증된 것입니다. 평가판은 인증 전에는 `Initial grace period`에, 인증 뒤에는 `Timebased activation expiration`에 남은 기간이 보입니다. 평가판은 제품 키로 바로 인증할 수 없습니다.
