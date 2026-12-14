# 윈도우 가상머신 ISO 생성 및 콘솔 확인

이 문서는 `ISO 파일` 설치 유형으로 Windows 인스턴스를 생성하고, 콘솔에서 설치 화면을 확인하고, 필요하면 Windows 11의 네트워크 요구 사항을 우회해 로컬 계정으로 먼저 진입하는 실습입니다. Windows 11과 Windows Server 2022·2025를 같은 순서로 설치합니다.

## 사전 준비
- Cloud:iA 웹콘솔 접근 가능
- 프로젝트 계정(`project-owner`)으로 로그인 가능
- 인스턴스에서 사용할 VPC와 서브넷이 사전에 생성되어 있어야 함
- Windows ISO 이미지 업로드 완료
  - Windows Server ISO는 업로드할 때 `OS 타입`이 자동으로 채워지지 않습니다. `Windows Server 2022`나 `Windows Server 2025` 중 맞는 것을 직접 고릅니다.
- Windows VM에는 Cloud:iA가 `virtio-win.iso`를 자동으로 바인드함

## 개요
1. [ISO 설치 유형으로 인스턴스 생성](#step-1)
2. [인스턴스 실행 및 콘솔 접속](#step-2)
3. [Windows 11 네트워크 연결 요구 사항 우회](#step-3)
4. [VirtIO 드라이버 설치와 IP 직접 입력](#step-4)
5. [직렬 콘솔(EMS) 사용 설정 (선택)](#step-5)
6. [시간대와 시계 맞추기](#step-6)

<a id="step-1"></a>
## 1단계: ISO 설치 유형으로 인스턴스 생성
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. `가상머신 > 인스턴스`에서 `생성`을 클릭합니다.
2. `인스턴스 이름`을 입력하고, `인스턴스 구성`에서 `직접 입력`을 선택해 `vCPU`와 `메모리`를 입력합니다. 맞는 인스턴스 타입이 있으면 `인스턴스 타입 선택`으로 골라도 됩니다.
3. 설치 유형에서 `ISO 파일`을 선택합니다.
4. ISO 파일을 선택하고 `디스크 크기 설정`을 펼쳐 부팅 디스크 크기를 입력합니다.
5. 네트워크 인터페이스(VPC/서브넷/보안그룹)를 설정합니다.
6. `생성`을 클릭합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 인스턴스 이름 | `example-instance-win-iso-001` |
| vCPU | `4` |
| 메모리 | `8 GB` |
| 설치 유형 | `ISO 파일` |
| ISO 파일 | `Win11_25H2_Korean_x64_v2.iso` |
| 디스크 크기 설정 | `64 GB` |
| VPC | `example-vpc` |
| 서브넷 | `example-public-subnet-001` |
| 보안그룹 | `example-vpc-default-sg` |

### 확인
- 인스턴스 생성 후 상태가 `종료됨`으로 표시됩니다.
- 상세 페이지의 설치 유형이 `ISO 파일`로 표시됩니다.

<a id="step-2"></a>
## 2단계: 인스턴스 실행 및 콘솔 접속
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. 인스턴스를 선택하고 `실행`을 클릭합니다. 실행 확인 창의 `실행 후 콘솔 열기`가 `그래픽 콘솔`인지 확인하고 실행합니다. `ISO 파일` 인스턴스는 처음부터 `그래픽 콘솔`로 선택되어 있습니다.
2. 실행 직후 그래픽 콘솔 창이 열립니다. 창이 열리지 않았으면 인스턴스 상세 화면 상단의 `콘솔`을 클릭하고, 열린 메뉴에서 `그래픽 콘솔`을 선택합니다.
3. `Press any key to boot from CD or DVD`가 보이면 바로 아무 키나 누릅니다. 몇 초 안에 누르지 않으면 설치 화면으로 넘어가지 않습니다. 이때는 다음 순서로 다시 부팅합니다.
   1. `Press any key to enter the Boot Manager Menu.`가 보이면 아무 키나 누릅니다.
   2. 회색 설정 화면에서 `Boot Manager`를 선택하고, `UEFI QEMU DVD-ROM` 항목을 선택합니다. 두 개가 보이면 위쪽 항목이 설치 ISO입니다.
   3. 다시 `Press any key to boot from CD or DVD`가 보이면 바로 아무 키나 누릅니다.
4. 그래픽 콘솔 화면에서 Windows 설치 초기 화면을 확인합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 대상 인스턴스 | `example-instance-win-iso-001` |
| 목표 상태 | `실행 중` |
| 부팅 장치 | `UEFI QEMU DVD-ROM` |

### 확인
- 그래픽 콘솔 창이 정상 열립니다.
- Windows 설치 화면이 표시됩니다.

### Windows Server 설치 화면에서 고를 항목
- 설치할 이미지는 `Windows Server 2022 Standard Evaluation (Desktop Experience)`처럼 Standard 판에서 이름 끝에 `(Desktop Experience)`가 붙은 항목을 고릅니다. 처음 선택되어 있는 항목은 바탕 화면이 없는 Server Core라서 이 문서의 화면 조작을 따라 할 수 없습니다. 화면 문구는 영어판 ISO 기준입니다.
- 설치 유형은 Windows Server 2022에서 `Custom: Install Microsoft Server Operating System only (advanced)`를 고릅니다. Windows Server 2025에서는 `Install Windows Server`를 고르고 `I agree everything will be deleted including files, apps, and settings`에 체크해야 `Next`를 누를 수 있습니다.
- 설치할 디스크는 `Drive 0 Unallocated Space`(2025는 `Disk 0 Unallocated Space`)를 고릅니다. 드라이버를 따로 넣지 않아도 디스크가 보입니다.
- 설치가 끝나면 `Administrator` 비밀번호를 정합니다.
- 잠금 화면에 `Press Ctrl+Alt+Delete to unlock.`이 보이면 그래픽 콘솔 왼쪽 가장자리의 탭을 눌러 도구 모음을 펼칩니다. 첫 번째 아이콘(`기타 키들 보이기`)을 누르고, 옆에 열린 아이콘 중 맨 아래 아이콘(`Ctrl+Alt+Del 보내기`)을 누른 뒤 비밀번호를 입력합니다. 아이콘에 마우스를 올리면 이름이 보입니다.

<a id="step-3"></a>
## 3단계: Windows 11 네트워크 연결 요구 사항 우회
**수행 계정/화면:** `그래픽 콘솔` / `Windows 설치 화면`

이 단계는 Windows 11 설치 중 네트워크 드라이버가 아직 잡히지 않았거나, 일단 Windows 바탕화면에 먼저 진입한 뒤 드라이버를 설치하고 싶을 때 사용합니다. Windows Server는 이 화면이 없으므로 4단계로 넘어갑니다.

### 절차
1. 네트워크 연결 화면에서 `Shift + F10`을 눌러 명령 프롬프트를 엽니다.
2. 다음 명령을 입력하고 Enter를 누릅니다.

```cmd
OOBE\BYPASSNRO
```

3. VM이 자동으로 재부팅되면 설치 과정을 다시 진행합니다.
4. 네트워크 연결 화면에서 `인터넷에 연결되어 있지 않음`을 선택합니다.
5. `제한된 설치로 계속`을 클릭해 로컬 계정으로 Windows에 먼저 진입합니다.
### 확인
- 네트워크 요구 사항 화면을 통과해 로컬 계정으로 Windows에 진입할 수 있습니다.

<a id="step-4"></a>
## 4단계: VirtIO 드라이버 설치와 IP 직접 입력
**수행 계정/화면:** `인스턴스 콘솔` / `Windows`

Windows에서는 `virtio-win.iso`를 이용해 네트워크, 스토리지, `QEMU Guest Agent`를 설치합니다. 설치 직후에는 네트워크 드라이버가 없어 네트워크가 동작하지 않으므로 드라이버를 먼저 설치합니다. 드라이버 CD는 설치 미디어와 같은 스토리지 도메인에 드라이버 ISO가 등록되어 있어야 자동으로 연결됩니다.

통합 설치 파일(`virtio-win-guest-tools`)을 실행하는 방법을 권장합니다. 네트워크, 저장소(SCSI 포함), `Balloon`, `Serial` 드라이버와 `QEMU Guest Agent`가 한 번에 설치되며, 이 인스턴스로 골든 이미지를 만들 때 필요한 저장소 드라이버도 함께 들어갑니다. `장치 관리자`에서 드라이버를 하나씩 설치하는 방법은 특정 장치만 직접 설치해야 할 때 씁니다.

### 방법 A. 통합 설치 파일 사용 (권장)
1. Windows에 로그인합니다.
2. `File Explorer > This PC`로 이동합니다.
3. CD-ROM에 연결된 `virtio-win.iso`를 엽니다.
4. ISO 루트의 `virtio-win-guest-tools`를 실행합니다.
5. 설치 마법사에 따라 설치를 완료합니다.
6. 필요하면 Windows를 재부팅합니다.

### 방법 B. 장치 관리자에서 개별 설치
1. `장치 관리자(Device Manager)`를 엽니다.
2. 경고 표시가 있는 네트워크 또는 스토리지 장치를 선택합니다.
3. `드라이버 업데이트`를 클릭합니다.
4. `드라이버를 검색하여 설치`를 선택합니다.
5. `virtio-win.iso` 안의 해당 드라이버 경로를 지정합니다.

### 드라이버 경로 예시
| 용도 | 경로 예시 |
|---|---|
| Windows 11 네트워크 드라이버 | `NetKVM\w11\amd64` |
| Windows Server 2022 네트워크 드라이버 | `NetKVM\2k22\amd64` |
| Windows Server 2025 네트워크 드라이버 | `NetKVM\2k25\amd64` |
| Windows 11 VirtIO-SCSI 드라이버 | `vioscsi\w11\amd64` |
| Windows Server 2022 VirtIO-SCSI 드라이버 | `vioscsi\2k22\amd64` |
| Windows Server 2025 VirtIO-SCSI 드라이버 | `vioscsi\2k25\amd64` |

### 확인
- `장치 관리자`에서 네트워크 또는 스토리지 장치의 경고 표시가 줄어들거나 해제됩니다.
- 필요하면 `Computer Management > Services`에서 `QEMU Guest Agent` 서비스 상태를 확인할 수 있습니다.

> 참고
>
> `virtio-win-guest-tools`를 실행하면 주요 `VirtIO` 드라이버와 `QEMU Guest Agent`를 함께 설치할 수 있습니다. 특정 장치만 직접 설치해야 하면 `장치 관리자`에서 위 경로를 지정합니다.

### IP 주소 직접 입력
VPC는 DHCP로 IP를 주지 않습니다. 드라이버를 설치해도 네트워크 어댑터에 IP를 직접 입력해야 통신할 수 있습니다. 먼저 인스턴스 상세에서 배정 IP를, 서브넷 상세에서 게이트웨이와 DNS를 확인해 둡니다. 아래 두 방법 중 하나를 사용합니다.

#### 방법 1. 네트워크 연결 화면에서 입력
1. `Win + R`을 눌러 `ncpa.cpl`을 실행합니다.
2. 네트워크 어댑터를 마우스 오른쪽 버튼으로 클릭하고 `속성`을 선택합니다.
3. `인터넷 프로토콜 버전 4(TCP/IPv4)`를 선택하고 `속성`을 클릭합니다.
4. IP 주소, 서브넷 마스크, 기본 게이트웨이, DNS 서버 주소를 수동으로 입력하고 `확인`을 클릭합니다. 서브넷 마스크는 서브넷 CIDR에 맞는 값을 입력합니다(예: `10.0.1.0/24`이면 `255.255.255.0`).

#### 방법 2. PowerShell에서 입력
관리자 권한 PowerShell에서 다음 명령을 실행합니다. 어댑터 이름이 `Ethernet`이 아니면 `Get-NetAdapter`로 확인한 이름을 씁니다. `-PrefixLength`는 서브넷 CIDR의 접두 길이입니다(예: `/24`이면 `24`).

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress <배정 IP> -PrefixLength 24 -DefaultGateway <게이트웨이>
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses <DNS>
```

#### 확인
- `ipconfig`에서 입력한 IP가 표시됩니다.
- 플로팅 IP로는 보안그룹에서 허용한 TCP 포트로 접속해 확인합니다. 예를 들어 Windows에서 원격 데스크톱을 켜고 보안그룹에 `TCP 3389`를 허용하면 플로팅 IP로 원격 데스크톱 연결이 됩니다. Windows 방화벽은 기본으로 `ping`에 응답하지 않으므로 `ping`이 실패해도 네트워크 설정이 틀린 것은 아닙니다.

> ⚠️ **주의:** IP를 입력하지 않으면 드라이버를 설치해도 통신할 수 없습니다. 이 IP는 이 인스턴스에만 적용됩니다. 이 인스턴스로 골든 이미지를 만들면 Sysprep이 고정 IP를 지우므로, 그 이미지로 만든 인스턴스마다 다시 입력해야 합니다. 자세한 내용은 [ISO로 설치한 Windows 인스턴스를 골든 이미지로 준비하기](./19-prepare-windows-instance-for-golden-image.md#step-4)를 참고하세요.

<a id="step-5"></a>
## 5단계: 직렬 콘솔(EMS) 사용 설정 (선택)
**수행 계정/화면:** `그래픽 콘솔` / `Windows 관리자 권한 CMD`

Windows는 직렬 콘솔을 기본으로 쓰지 않아, 이대로 `직렬 콘솔`에 접속하면 빈 화면만 보입니다. EMS(Emergency Management Services)를 켜 두면 네트워크가 끊겨 원격 데스크톱이 안 될 때도 직렬 콘솔의 텍스트 관리 콘솔(SAC)로 들어가 명령을 실행할 수 있습니다.
Windows 11 같은 클라이언트 Windows는 SAC가 기본으로 설치되어 있지 않아 1번부터 진행합니다. Windows Server는 SAC가 기본으로 들어 있으므로 2번부터 진행합니다.

### 절차
1. (Windows 11 등 클라이언트 Windows만) 관리자 권한 명령 프롬프트에서 SAC 구성 요소를 설치합니다. 이 명령은 Windows Update에서 파일을 받으므로 인터넷 연결이 필요합니다. 인터넷에 연결할 수 없는 환경이면 Windows 선택적 기능의 설치 원본을 따로 준비해야 합니다.

   ```cmd
   DISM /Online /Add-Capability /CapabilityName:Windows.Desktop.EMS-SAC.Tools~~~~0.0.1.0
   ```

2. 관리자 권한 명령 프롬프트에서 EMS를 켭니다.

   ```cmd
   bcdedit /ems {current} on
   bcdedit /emssettings EMSPORT:1 EMSBAUDRATE:115200
   ```

3. 인스턴스를 재부팅합니다.
4. 인스턴스 상세의 `콘솔` 메뉴에서 `직렬 콘솔`을 엽니다.

### 확인
- 직렬 콘솔에 `SAC>` 프롬프트가 나타납니다. 비어 있으면 `Enter`를 입력합니다.
- `cmd`를 입력하면 새 명령 프롬프트 채널이 만들어지고 채널 이름(예: `Cmd0001`)이 표시됩니다. `ch`를 입력해 채널 목록에서 그 채널의 번호를 확인한 뒤 `ch -si <번호>`로 전환하고, 아무 키나 눌러 채널로 들어갑니다. 사용자 이름, 도메인, 암호를 차례로 입력하면 명령 프롬프트를 쓸 수 있습니다. 로컬 계정이면 도메인에 컴퓨터 이름을 입력합니다.
- `SAC>`로 돌아오려면 `Esc`, `Tab`, `0`을 차례로 누르고, 채널 전환 화면이 나오면 아무 키나 한 번 더 누릅니다.

> ⚠️ **주의:** `SAC>` 프롬프트에서는 Windows에 로그인하지 않아도 재시작, 종료, IP 설정 변경, 프로세스 종료 같은 명령을 실행할 수 있습니다. EMS를 켜면 이 인스턴스의 직렬 콘솔 접속 권한(`instanceconsole-edit`)을 가진 사용자는 누구나 이 명령을 쓸 수 있으므로, 권한을 누구에게 주었는지 함께 확인하세요.

> 💡 SAC는 텍스트 전용입니다. 바탕 화면이나 설치 마법사처럼 그래픽 화면이 필요한 작업은 그래픽 콘솔을 사용하세요. 직렬 콘솔 사용법은 [콘솔로 부팅 문제 진단하기](24-troubleshoot-boot-with-console.md)를 참고하세요.

<a id="step-6"></a>
## 6단계: 시간대와 시계 맞추기
**수행 계정/화면:** `그래픽 콘솔` / `Windows 관리자 권한 CMD`

Cloud:iA 인스턴스의 하드웨어 시계는 UTC(협정 세계시)를 따릅니다. Windows는 이 시계를 현지 시각으로 읽으므로, 그대로 두면 Windows 시계가 한국 시각보다 9시간 늦습니다. 아래 설정으로 시간대를 서울로 바꾸고, Windows가 하드웨어 시계를 UTC로 읽게 합니다.

골든 이미지로 만들 인스턴스라면 `Sysprep` 전에 설정합니다. 이 설정은 골든 이미지로 만든 인스턴스에 그대로 남습니다.

### 절차
1. 관리자 권한 명령 프롬프트를 엽니다.
2. 다음 두 명령을 실행합니다. 첫 줄은 시간대를 `(UTC+09:00) 서울`로 바꾸고, 둘째 줄은 하드웨어 시계를 UTC로 읽게 합니다.

   ```cmd
   tzutil /s "Korea Standard Time"
   reg add HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
   ```

3. Cloud:iA 웹에서 인스턴스를 `종료`한 뒤 다시 `실행`합니다. 이번에는 Windows 안의 다시 시작(`shutdown /r`)이나 Cloud:iA 웹의 `재부팅`을 쓰지 않습니다. 시간대를 바꿀 때 Windows가 하드웨어 시계 값도 바꿔 두는데, 다시 시작하면 그 값이 남아 시계가 크게 어긋납니다. `종료`했다가 `실행`해야 하드웨어 시계가 UTC로 돌아옵니다. 이렇게 한 번 껐다 켠 뒤에는 다시 시작해도 시계가 맞습니다.

### 확인
- 다시 로그인한 뒤 `tzutil /g`를 실행하면 `Korea Standard Time`이 표시됩니다.
- `reg query HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation /v RealTimeIsUniversal`을 실행하면 `0x1`이 표시됩니다.
- 작업 표시줄 시계가 현재 한국 시각과 같습니다. 시계가 어긋나 있으면 다시 `종료`한 뒤 `실행`합니다.

> 💡 **참고:** 인터넷 시간 서버와 동기화되는 환경에서는 설정하기 전에도 시계가 맞아 보일 수 있습니다. 폐쇄망에서는 시계를 손으로 맞춰도 인스턴스를 종료했다가 실행하면 다시 9시간 늦어지므로 꼭 설정합니다.
