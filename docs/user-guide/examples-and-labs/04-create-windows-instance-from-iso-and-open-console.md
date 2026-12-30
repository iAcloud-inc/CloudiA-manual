# ISO로 Windows 인스턴스 만들고 콘솔로 확인하기

이 문서는 `ISO 파일` 설치 유형으로 Windows 인스턴스를 생성하고, 콘솔에서 설치 화면을 확인하고, 필요하면 Windows 11의 네트워크 요구 사항을 우회해 로컬 계정으로 먼저 진입한 뒤, 게스트 도구로 드라이버와 `QEMU Guest Agent`를 설치하고 시간대를 맞추는 실습입니다. Windows 11과 Windows Server 2022·2025를 같은 순서로 설치합니다.

## 사전 준비
- Cloud:iA 웹콘솔 접근 가능
- 프로젝트 계정(`project-owner`)으로 로그인 가능
- 인스턴스에서 사용할 VPC와 서브넷이 사전에 생성되어 있어야 함
- Windows ISO 이미지 업로드 완료
  - Windows Server ISO는 업로드할 때 `OS 유형`이 자동으로 채워지지 않습니다. `Windows Server 2022`나 `Windows Server 2025` 중 맞는 것을 직접 고릅니다.
- Windows VM에는 Cloud:iA가 게스트 도구 CD(virtio-win 드라이버 포함)를 자동으로 연결함

## 개요
1. [ISO 설치 유형으로 인스턴스 생성](#step-1)
2. [인스턴스 실행 및 콘솔 접속](#step-2)
3. [Windows 11 네트워크 연결 요구 사항 우회](#step-3)
4. [게스트 도구 설치](#step-4)
5. [시간대 바꾸기](#step-5)
6. [IP 주소 직접 입력 (고정 IP나 호스트 망을 쓸 때)](#step-6)
7. [직렬 콘솔(EMS) 사용 설정 (선택)](#step-7)

<a id="step-1"></a>
## 1단계: ISO 설치 유형으로 인스턴스 생성
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. `가상머신 > 인스턴스`에서 `생성`을 클릭합니다. 생성 화면 맨 위 `생성 방식`에서 `직접 설정`을 고릅니다.
2. `기본 정보` 섹션에서 `인스턴스 이름`을 입력합니다.
3. `설치 유형`에서 `ISO 파일`을 선택하고, `선택`을 클릭해 ISO 파일을 고릅니다.
4. `설치 유형` 아래 `부팅 디스크 크기`를 입력합니다.
5. `인스턴스 구성`에서 `직접 입력`을 선택해 `vCPU`와 `메모리`를 입력합니다. 맞는 인스턴스 타입이 있으면 `인스턴스 타입 선택`으로 골라도 됩니다.
6. `네트워크 인터페이스 구성` 섹션에서 네트워크 인터페이스(VPC/서브넷/보안그룹)를 설정합니다.
7. `스토리지` 섹션의 `CD/DVD 드라이브` 표에 고른 ISO가 `설치 미디어`로, `cloudia-guest-tools-<버전>`이 `게스트 도구 CD`로 붙어 있는지 확인합니다. Windows ISO로 만들 때 게스트 도구 CD는 기본으로 연결됩니다. 이 실습에서는 해제하지 않습니다.
8. 오른쪽 `생성 단계` 아래의 `생성`을 클릭합니다. 확인 창 `인스턴스 생성`이 열리면 입력 요약을 확인하고 창의 `생성`을 클릭합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 인스턴스 이름 | `example-instance-win-iso-001` |
| 설치 유형 | `ISO 파일` |
| ISO 파일 | `Win11_25H2_Korean_x64_v2.iso` |
| vCPU | `4` |
| 메모리 | `8 GB` |
| 부팅 디스크 크기 | `64 GB` |
| VPC | `example-vpc` |
| 서브넷 | `example-public-subnet-001` |
| 보안그룹 | `example-vpc-default-sg` |

### 확인
- 인스턴스 생성 후 상태가 `종료됨`으로 표시됩니다.
- 상세 페이지의 설치 유형이 `ISO 파일`로 표시됩니다.
- 상세 페이지 `디스크 및 CD/DVD` 탭에서 부팅 디스크의 `버스 타입`을 확인합니다. Windows 10·11과 Windows Server 2016·2019·2022·2025 ISO는 `고급 설정` > `부팅·보안`의 `디스크 연결`이 `자동`이면 `SCSI`로 연결되고, 설치 화면이 게스트 도구 CD에서 디스크·네트워크 드라이버를 찾도록 응답 파일 CD가 함께 연결됩니다. 그 밖의 ISO는 `SATA`로 연결됩니다. 자세한 기준은 [인스턴스 > 디스크 연결](../../project/vm/instance/instance.md#디스크-연결)을 확인합니다.

<a id="step-2"></a>
## 2단계: 인스턴스 실행 및 콘솔 접속
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. 인스턴스를 선택하고 `실행`을 클릭합니다.
2. 실행 확인 창의 `실행 후 콘솔 열기`에서 `그래픽 콘솔`이 골라져 있는 것을 확인하고 `실행`을 클릭합니다. 그래픽 콘솔 창이 바로 열립니다. 창이 열리지 않으면 브라우저의 팝업 차단을 풀거나, 인스턴스 상세 화면 상단의 `콘솔`을 클릭하고 `그래픽 콘솔`을 선택합니다.
3. `Press any key to boot from CD or DVD` 문구가 보이면 바로 아무 키나 누릅니다. 몇 초 안에 누르지 않으면 설치 화면으로 넘어가지 않습니다. UEFI 부팅이면 다음 순서로 다시 부팅합니다.
   1. `Press any key to enter the Boot Manager Menu.`가 보이면 아무 키나 누릅니다.
   2. 회색 설정 화면에서 `Boot Manager`를 선택하고, 설치 ISO 이름이 붙은 `UEFI QEMU DVD-ROM <ISO 이름>` 항목을 선택합니다. `GUEST-TOOLS`가 붙은 항목은 게스트 도구 CD입니다.
   3. 다시 `Press any key to boot from CD or DVD`가 보이면 바로 아무 키나 누릅니다.

   BIOS 부팅이면 부팅 장치 선택 화면에서 ISO 볼륨 이름이 괄호로 붙은 `DVD/CD` 항목을 선택합니다.
4. 그래픽 콘솔 화면에서 Windows 설치 초기 화면을 확인합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 대상 인스턴스 | `example-instance-win-iso-001` |
| 목표 상태 | `실행 중` |
| 부팅 장치 | `UEFI QEMU DVD-ROM <설치 ISO 이름>`(UEFI 부팅) |

### 확인
- 그래픽 콘솔 창이 정상 열립니다.
- Windows 설치 화면이 표시됩니다.
- 설치 위치를 고르는 화면에 부팅 디스크가 보입니다. 드라이버를 직접 불러오지 않아도 됩니다.

> 💡 설치 위치 화면에 디스크가 보이지 않으면 인스턴스를 종료한 뒤 편집에서 `디스크 연결`을 `SATA`로 바꾸고 다시 설치합니다.

### Windows Server 설치 화면에서 고를 항목
- 설치할 이미지는 `Windows Server 2022 Standard Evaluation (Desktop Experience)`처럼 Standard 판에서 이름 끝에 `(Desktop Experience)`가 붙은 항목을 고릅니다. 처음 선택되어 있는 항목은 바탕 화면이 없는 Server Core라서 이 문서의 화면 조작을 따라 할 수 없습니다. Server Core로 설치했다면 설정을 명령으로 합니다. 명령 창 여는 법과 주요 명령은 [Windows 인스턴스 안에서 설정 바꾸기](./33-change-windows-settings-in-guest.md)를 참고합니다. 화면 문구는 영어판 ISO 기준입니다.
- 설치 유형은 Windows Server 2022에서 `Custom: Install Microsoft Server Operating System only (advanced)`를 고릅니다. Windows Server 2025에서는 `Install Windows Server`를 고르고 `I agree everything will be deleted including files, apps, and settings`에 체크해야 `Next`를 누를 수 있습니다.
- 설치할 디스크는 `Drive 0 Unallocated Space`(2025는 `Disk 0 Unallocated Space`)를 고릅니다. 드라이버를 따로 넣지 않아도 디스크가 보입니다.
- 설치가 끝나면 `Administrator` 비밀번호를 정합니다.
- 잠금 화면에 `Press Ctrl+Alt+Delete to unlock.`이 보이면 그래픽 콘솔 왼쪽 가장자리의 탭을 눌러 도구 모음을 펼칩니다. 첫 번째 아이콘(`기타 키들 보이기`)을 누르고, 옆에 열린 아이콘 중 맨 아래 아이콘(`Ctrl+Alt+Del 보내기`)을 누른 뒤 비밀번호를 입력합니다. 아이콘에 마우스를 올리면 이름이 보입니다.

<a id="step-3"></a>
## 3단계: Windows 11 네트워크 연결 요구 사항 우회
**수행 계정/화면:** `그래픽 콘솔` / `Windows 설치 화면`

Windows 11은 설치 중 네트워크 연결을 요구합니다. 네트워크 드라이버가 없거나 인터넷에 나갈 수 없으면 이 화면에서 더 진행하지 못합니다. 이럴 때 이 단계로 네트워크 연결 없이 로컬 계정으로 먼저 진입한 뒤, 4단계에서 게스트 도구를 설치합니다. 설치 화면이 네트워크 연결을 묻지 않고 지나가면 이 단계는 건너뜁니다. Windows Server는 이 단계가 필요 없습니다.

### 절차
1. 네트워크 연결 화면에서 `Shift + F10`을 누릅니다. 몇 초 뒤 명령 프롬프트 창이 열립니다.
2. 명령 프롬프트 창 안을 한 번 클릭한 뒤 다음 명령을 입력하고 Enter를 누릅니다. 창을 클릭하지 않으면 입력이 뒤의 설치 화면으로 들어갑니다.

```cmd
OOBE\BYPASSNRO
```

3. VM이 자동으로 재부팅되면 설치 과정을 다시 진행합니다.
4. 네트워크 연결 화면에서 `인터넷에 연결되어 있지 않음`을 선택합니다.
5. `제한된 설치로 계속`을 클릭해 로컬 계정으로 Windows에 먼저 진입합니다.

### 확인
- 네트워크 요구 사항 화면을 통과해 로컬 계정으로 Windows에 진입할 수 있습니다.

<a id="step-4"></a>
## 4단계: 게스트 도구 설치
**수행 계정/화면:** `인스턴스 콘솔` / `Windows`

ISO로 설치한 Windows에는 `Balloon`, `Serial` 드라이버와 `QEMU Guest Agent`가 없습니다. Windows 10·11과 Windows Server 2016·2019·2022·2025는 설치할 때 디스크·네트워크 드라이버가 함께 들어가지만, 그 밖의 판은 네트워크·저장소(SCSI 포함) 드라이버도 없습니다. 설치 직후에는 `장치 관리자`에 경고 표시가 남고, 인스턴스 상세의 `게스트 에이전트`도 `연결 안 됨`으로 표시됩니다.

Cloud:iA는 Windows 인스턴스에 게스트 도구 CD(virtio-win 드라이버 포함)를 자동으로 연결합니다. 이 CD의 `setup.cmd`를 실행하면 다음을 한 번에 합니다. 여러 번 실행해도 결과가 같습니다.

- 위 드라이버와 `QEMU Guest Agent`를 설치합니다. 이미 같은 판이나 더 새 판이 있으면 건너뜁니다. 이 인스턴스로 이미지를 만들 때 필요한 저장소 드라이버도 함께 들어갑니다.
- `QEMU Guest Agent`가 Cloud:iA가 쓰는 요청만 받도록 막습니다. 설치 직후의 `QEMU Guest Agent`는 게스트 안에서 명령을 실행하는 요청까지 모두 받기 때문입니다. Windows가 켜질 때마다 이 설정이 유지되는지 확인하는 작업도 등록합니다.
- [IP 설정 도구](#step-6-ip-tool)를 `C:\Program Files\CloudiA\GuestTools\`에 둡니다.
- 끝에 IP를 확인합니다. DHCP로 IP를 받은 인터페이스는 그대로 둡니다. IP를 받지 못했거나 다른 고정 IP가 들어 있으면 이 인스턴스의 IP 값을 보여 주고 고정 IP로 넣을지 묻습니다.

게스트 도구 CD가 보이지 않으면 인스턴스 상세 `인스턴스 구성 요소 > 디스크 및 CD/DVD`에서 `게스트 도구 CD 연결`이 보이는지 확인하고, 보이면 눌러 연결합니다. 연결할 때 게스트 도구 ISO를 찾지 못하면 스토리지 도메인에 게스트 도구 ISO가 등록되지 않은 것입니다. 관리자에게 문의합니다.

### 절차
1. 그래픽 콘솔에서 Windows에 로그인합니다. 네트워크 드라이버를 설치하는 동안 원격 데스크톱 연결이 잠깐 끊길 수 있으므로 콘솔에서 진행합니다.
2. `File Explorer > This PC`에서 볼륨 이름이 `CLOUDIA_TOOLS`인 CD 드라이브의 문자를 확인합니다.
3. `Windows 키 + R`을 눌러 `cmd`를 입력하고 `Ctrl+Shift+Enter`를 눌러 관리자 권한 명령 프롬프트를 엽니다. `사용자 계정 컨트롤` 창이 나타나면 `예`를 누릅니다.
4. CD 드라이브로 옮겨 `setup.cmd`를 실행합니다. CD 드라이브 문자가 `D:`가 아니면 바꿔 씁니다.

   ```cmd
   D:
   setup.cmd
   ```

5. 드라이버 설치가 끝나면 IP 확인 결과를 봅니다. DHCP로 IP를 받았으면 `Already set ... by DHCP`가 보이고 묻지 않습니다. 할 일이 없으므로 6번으로 갑니다.
   - 아직 IP를 받지 못했으면 `Waiting up to 45 seconds for an IP address from DHCP`가 보이고 45초까지 기다립니다.
   - `Set these IP values now? [Y/n]`가 보이면 DHCP로 IP를 받지 못했거나 다른 고정 IP가 들어 있는 것입니다. 호스트 망 인터페이스이거나 고정 IP를 쓰려면 값이 인스턴스 상세의 `네트워크 인터페이스` 탭과 같은지 확인하고 `Y`를 입력합니다. 그 밖에는 `N`을 입력하고 [IP를 받지 못할 때](../../project/network/subnet/subnet.md#ip를-받지-못할-때)를 확인합니다.
   - 원격 데스크톱으로 접속했거나 어댑터에 다른 고정 IP가 있으면 `WARN`으로 이유가 보이고, 그냥 Enter를 누르면 `N`으로 처리됩니다(`[y/N]`).
   - 결과 줄의 뜻은 [6단계 방법 3의 결과 표](#step-6-ip-tool)와 같습니다.
6. 창에 `Done. Restart to finish.`가 보이면 Windows를 다시 시작합니다. 다시 시작하기 전에는 Cloud:iA가 `QEMU Guest Agent`에 닿지 않을 수 있습니다. `Done.`만 보이면 다시 시작하지 않아도 됩니다.

### 확인
- `장치 관리자`에서 네트워크, 스토리지 장치의 경고 표시가 없습니다.
- `Computer Management > Services`에서 `QEMU Guest Agent` 서비스가 실행 중입니다.
- `ipconfig`의 IP가 인스턴스 상세 `네트워크 인터페이스` 탭의 IP와 같습니다.
- Cloud:iA 웹에서 인스턴스 상세의 `게스트 에이전트`가 `연결됨`으로 바뀝니다. 바로 바뀌지 않으면 화면을 새로고침합니다. `확인 중`이면 잠시 뒤 다시 확인합니다.
- 창에 `ERROR`로 시작하는 줄이 보였다면 설치가 끝나지 않은 것입니다. 기록은 `C:\Program Files\CloudiA\GuestTools\logs\setup.log`에 남습니다.

> 참고
>
> - 묻지 않고 실행하려면 `setup.cmd -Network`(IP가 없거나 값이 다르면 고정 IP로 넣고, DHCP로 받은 IP는 그대로 둠)나 `setup.cmd -NoNetwork`(IP는 넣지 않음)를 씁니다. 드라이버는 설치했지만 IP를 넣지 못하면 종료 코드 `2`로 끝납니다. 재부팅이 필요하면 `3010`으로 끝나니 재부팅한 뒤 `set-network.cmd`를 실행합니다.
> - 그룹 정책으로 PowerShell 실행 정책을 `AllSigned`나 `Restricted`로 강제한 Windows에서는 `setup.cmd`가 실행되지 않습니다. 이때는 관리자에게 문의합니다.

### 장치 관리자에서 개별 설치
특정 장치만 직접 설치해야 할 때 쓰는 방법입니다. 보통은 위의 `setup.cmd`를 권장합니다.

1. `장치 관리자(Device Manager)`를 엽니다.
2. 경고 표시가 있는 네트워크 또는 스토리지 장치를 선택합니다.
3. `드라이버 업데이트`를 클릭합니다.
4. `드라이버를 검색하여 설치`를 선택합니다.
5. 게스트 도구 CD 안의 해당 드라이버 경로를 지정합니다.

| 용도 | 경로 예시 |
|---|---|
| Windows 10 네트워크 드라이버 | `NetKVM\w10\amd64` |
| Windows 11 네트워크 드라이버 | `NetKVM\w11\amd64` |
| Windows Server 2016 네트워크 드라이버 | `NetKVM\2k16\amd64` |
| Windows Server 2019 네트워크 드라이버 | `NetKVM\2k19\amd64` |
| Windows Server 2022 네트워크 드라이버 | `NetKVM\2k22\amd64` |
| Windows Server 2025 네트워크 드라이버 | `NetKVM\2k25\amd64` |
| Windows 10 VirtIO-SCSI 드라이버 | `vioscsi\w10\amd64` |
| Windows 11 VirtIO-SCSI 드라이버 | `vioscsi\w11\amd64` |
| Windows Server 2016 VirtIO-SCSI 드라이버 | `vioscsi\2k16\amd64` |
| Windows Server 2019 VirtIO-SCSI 드라이버 | `vioscsi\2k19\amd64` |
| Windows Server 2022 VirtIO-SCSI 드라이버 | `vioscsi\2k22\amd64` |
| Windows Server 2025 VirtIO-SCSI 드라이버 | `vioscsi\2k25\amd64` |

<a id="step-5"></a>
## 5단계: 시간대 바꾸기
**수행 계정/화면:** `인스턴스 콘솔` / `Windows`

Windows는 설치 직후 시간대가 태평양 표준시로 잡혀 있습니다. 한국에서 쓰려면 시간대를 서울로 바꿉니다.

### 절차
1. `시작 > 설정 > 시간 및 언어 > 날짜 및 시간`으로 이동합니다.
2. `시간대`에서 `(UTC+09:00) 서울`을 선택합니다.

관리자 권한 PowerShell에서 바꿀 수도 있습니다.

```powershell
Set-TimeZone -Id "Korea Standard Time"
```

### 확인
- 작업 표시줄의 시계가 한국 시각과 같습니다.

> 참고
>
> 인스턴스의 `하드웨어 시계` 설정과 Windows 시간대의 관계는 [인스턴스 — 가상머신 시계](../../project/vm/instance/instance.md#가상머신-시계)를 참고하세요.

<a id="step-6"></a>
## 6단계: IP 주소 직접 입력 (고정 IP나 호스트 망을 쓸 때)
**수행 계정/화면:** `인스턴스 콘솔` / `Windows`

VPC 인터페이스는 [DHCP로 IP를 받으므로](../../project/network/subnet/subnet.md#인스턴스가-ip를-받는-방법dhcp) 보통 이 단계가 필요 없습니다. `ipconfig`의 IP가 인스턴스 상세 `네트워크 인터페이스` 탭의 IP와 같으면 건너뜁니다. 아래 두 경우에만 IP를 직접 입력합니다.

- 호스트 망 인터페이스: 호스트 망에는 DHCP가 없습니다.
- 고정 IP를 쓰는 인터페이스: 게스트 안에 넣어 둔 값이 인스턴스 상세의 값과 다르면 맞춥니다. 고정 IP가 꼭 필요하지 않으면 네트워크 어댑터를 자동(DHCP)으로 되돌립니다.

먼저 인스턴스 상세 화면의 `네트워크 인터페이스` 탭에서 IP 주소, 서브넷 마스크, 기본 게이트웨이, DNS 서버를 확인해 둡니다. 기본 게이트웨이와 DNS 서버는 기본 인터페이스에만 넣습니다. 아래 세 방법 중 하나를 사용합니다. 인터페이스가 여러 개이면 방법 3이 편합니다.

> 참고
>
> DHCP로 IP를 받는 인터페이스를 고정 IP로 바꾸려면 방법 1을 씁니다. 방법 3의 도구는 DHCP로 받은 IP를 그대로 둡니다. 고정 IP로 바꾸면 Cloud:iA에서 IP를 바꿔도 게스트는 예전 IP를 계속 씁니다.

### 방법 1. 네트워크 연결 화면에서 입력
1. `Win + R`을 눌러 `ncpa.cpl`을 실행합니다.
2. 네트워크 어댑터를 마우스 오른쪽 버튼으로 클릭하고 `속성`을 선택합니다.
3. `인터넷 프로토콜 버전 4(TCP/IPv4)`를 선택하고 `속성`을 클릭합니다.
4. `네트워크 인터페이스` 탭에서 확인한 IP 주소, 서브넷 마스크, 기본 게이트웨이, DNS 서버 주소를 입력하고 `확인`을 클릭합니다.

### 방법 2. PowerShell에서 입력
IP가 없는 어댑터에 씁니다. 이미 고정 IP가 있는 어댑터는 방법 1이나 방법 3으로, DHCP로 IP를 받은 어댑터는 방법 1로 바꿉니다. 관리자 권한 PowerShell에서 다음 명령을 실행합니다. 기본 인터페이스가 아니면 `-DefaultGateway`와 둘째 줄은 뺍니다. 어댑터 이름이 `Ethernet`이 아니면 `Get-NetAdapter`로 확인한 이름을 씁니다. `-PrefixLength`는 서브넷 마스크의 접두 길이입니다(예: `255.255.255.0`이면 `24`).

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress <배정 IP> -PrefixLength 24 -DefaultGateway <게이트웨이>
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses <DNS>
```

<a id="step-6-ip-tool"></a>
### 방법 3. 게스트 도구의 IP 설정 도구로 입력
CloudiA는 인스턴스를 실행할 때 네트워크 인터페이스마다 IP 주소·접두 길이·게이트웨이·DNS 값을 게스트에 실어 둡니다. IP 설정 도구는 이 값을 읽어 `MAC 주소`가 같은 어댑터에 한 번에 입력합니다. DHCP로 같은 IP를 받은 어댑터는 그대로 둡니다. IP가 없는 어댑터가 있으면 DHCP 응답을 45초까지 기다린 뒤 입력합니다.

도구는 두 곳에서 실행할 수 있습니다. 게스트 도구 CD(virtio-win 드라이버 포함)의 `setup.cmd`로 게스트 도구를 설치했다면 `C:\Program Files\CloudiA\GuestTools\`에 있습니다. 설치하지 않았어도 게스트 도구 CD에서 바로 실행할 수 있습니다.

1. 콘솔에서 Windows에 로그인합니다. 원격 데스크톱으로 접속한 어댑터를 바꾸면 접속이 끊기므로 콘솔을 씁니다.
2. 도구를 실행합니다. 게스트 도구를 설치한 경우 명령 프롬프트(cmd)에서 다음 명령을 실행합니다.

   ```cmd
   "C:\Program Files\CloudiA\GuestTools\set-network.cmd"
   ```

   PowerShell에서는 앞에 `&`를 붙입니다.

   ```powershell
   & "C:\Program Files\CloudiA\GuestTools\set-network.cmd"
   ```

   설치하지 않았다면 게스트 도구 CD의 `cloudia\runtime` 폴더에서 실행합니다. CD 드라이브 문자가 `D:`가 아니면 바꿔 씁니다.

   ```cmd
   D:\cloudia\runtime\set-network.cmd
   ```

   `파일 탐색기`에서 `set-network.cmd`를 두 번 눌러도 됩니다.
3. 관리자 권한이 아니면 사용자 계정 컨트롤 창이 뜹니다. 승인하면 관리자 권한의 새 창에서 실행되고, 결과를 읽을 수 있게 창이 열려 있습니다.
4. 창에 나온 결과를 확인합니다.

| 결과 | 뜻 |
|---|---|
| `Set <어댑터 이름> (<MAC 주소>): <IP>/<접두 길이> ...` | 값을 입력했습니다. |
| `Already set ...` | 이미 같은 값이라 그대로 두었습니다. 끝에 `by DHCP`가 붙으면 DHCP로 받은 IP입니다. |
| `No adapter with MAC ... Skipped.` | 그 `MAC 주소`의 어댑터가 없어 건너뛰었습니다. |
| `No CloudiA network values in this VM. IP not changed.` | 게스트에 실린 값이 없습니다. 인스턴스를 `종료`했다가 다시 `실행`한 뒤 도구를 실행합니다. |
| `Failed ...` | 입력에 실패했습니다. 메시지를 확인하고 방법 1로 직접 입력합니다. |

> 주의
>
> - 도구가 쓰는 값은 CloudiA에서 인스턴스를 마지막으로 `실행`할 때 실린 값입니다. 인스턴스가 실행 중일 때 네트워크 인터페이스나 IP를 바꿨다면 인스턴스를 `종료`했다가 다시 `실행`한 뒤 도구를 실행합니다. `재부팅`으로는 값이 바뀌지 않습니다.
> - 기본 게이트웨이와 DNS 서버는 기본 인터페이스에만 입력합니다. 게이트웨이가 없는 어댑터에는 기본 경로를 만들지 않고, 있던 기본 경로는 지웁니다.
> - 값에 없는 어댑터는 건드리지 않고, 건드리지 않았다고 알려 줍니다.

### 확인
- `ipconfig`에서 입력한 IP가 표시됩니다.
- 플로팅 IP로는 보안그룹에서 허용한 TCP 포트로 접속해 확인합니다. 예를 들어 Windows에서 원격 데스크톱을 켜고 보안그룹에 `TCP 3389`를 허용하면 플로팅 IP로 원격 데스크톱 연결이 됩니다. 자세한 절차는 [원격 데스크톱(RDP)으로 Windows 인스턴스 접속하기](./26-access-windows-instance-with-rdp.md)를 확인합니다. Windows 방화벽은 기본으로 `ping`에 응답하지 않으므로 `ping`이 실패해도 네트워크 설정이 틀린 것은 아닙니다.

> ⚠️ **주의:** 여기서 입력한 IP는 이 인스턴스에만 적용됩니다. 이 인스턴스를 Sysprep으로 일반화해 만든 이미지로 새 인스턴스를 만들면, 처음 실행할 때 Cloud:iA가 새 인스턴스의 네트워크를 설정하고 여기서 입력한 IP는 지웁니다. 자세한 내용은 [ISO로 설치한 Windows 인스턴스를 이미지로 만들기 전 준비하기 — 새 인스턴스의 첫 부팅에서 할 일](./19-prepare-windows-instance-for-golden-image.md#first-boot)을 참고하세요.

<a id="step-7"></a>
## 7단계: 직렬 콘솔(EMS) 사용 설정 (선택)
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
