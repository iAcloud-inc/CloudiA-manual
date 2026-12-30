# ISO로 설치한 Windows 인스턴스를 이미지로 만들기 전 준비하기

이 문서는 `ISO 파일`로 설치한 Windows 인스턴스를 이미지로 만들 수 있도록 준비하는 실습입니다. 게스트 도구 설치, `BitLocker` 확인, 이미지에 남길 계정 정리, `setup.cmd -GoldenImage`로 일반화(`Sysprep`)하고 끄기까지 설명합니다.

Cloud:iA는 Windows 이미지를 제공하지 않습니다. 자기 라이선스 매체로 설치한 Windows로 이미지를 만듭니다. 이 문서대로 만든 이미지로 인스턴스를 만들면, 처음 실행할 때 Cloud:iA가 컴퓨터 이름·IP·입력한 계정을 넣습니다.

> 참고
>
> 이 절차는 Windows Server 2022·2025와 Windows 11에서 확인했습니다. Windows Server 2012·2012 R2는 Microsoft 지원이 끝나 확인 범위에 넣지 않았습니다.

## 사전 준비
- Cloud:iA 웹콘솔 접근 가능
- 프로젝트 계정(`project-owner`)으로 로그인 가능
- Windows ISO로 설치한 인스턴스가 준비되어 있어야 함
- Windows VM에는 Cloud:iA가 게스트 도구 CD(virtio-win 드라이버 포함)를 자동으로 연결함
- 관련 실습을 먼저 확인하면 진행이 쉬움
  - [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기](./04-create-windows-instance-from-iso-and-open-console.md)
  - [준비한 인스턴스를 이미지로 만들어 새 인스턴스 실행하기](./16-create-golden-image-from-snapshot.md)

## 개요
1. [게스트 도구, 시계 확인](#step-1)
2. [BitLocker 상태 확인 및 복호화](#step-2)
3. [계정 정리 후 setup.cmd -GoldenImage 실행](#step-3)
4. [스냅샷과 이미지 생성으로 이어가기](#step-4)

<a id="step-1"></a>
## 1단계: 게스트 도구, 시계 확인
**수행 계정/화면:** `인스턴스 콘솔` / `Windows`

### 절차
1. Windows에 로그인합니다.
2. 게스트 도구를 설치하지 않았다면 게스트 도구 CD의 `setup.cmd`를 실행합니다. 절차는 [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기 — 4단계](./04-create-windows-instance-from-iso-and-open-console.md#step-4)와 같습니다. 3단계의 `setup.cmd -GoldenImage`도 게스트 도구를 설치하지만, 네트워크가 되어야 Windows 업데이트를 마칠 수 있으므로 먼저 설치합니다.
3. `장치 관리자`에서 네트워크, 스토리지 장치가 정상 인식되는지 확인합니다.
4. Cloud:iA 웹의 인스턴스 상세에서 `게스트 에이전트`가 `연결됨`인지 확인합니다.
5. 시간대가 태평양 표준시 그대로면 [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기 — 5단계](./04-create-windows-instance-from-iso-and-open-console.md#step-5)를 따라 서울로 바꿉니다. 시간대·언어·키보드는 이미지로 만든 인스턴스에 그대로 남습니다.

### 확인
- 네트워크, 스토리지 장치에 경고 표시가 없습니다.
- 인스턴스 상세의 `게스트 에이전트`가 `연결됨`입니다.

<a id="step-2"></a>
## 2단계: BitLocker 상태 확인 및 복호화
**수행 계정/화면:** `인스턴스 콘솔` / `관리자 권한 CMD 또는 PowerShell`

Windows 11 템플릿이나 이미지를 만들기 전에는 `BitLocker` 자동 암호화 여부를 확인합니다. 암호화가 켜져 있으면 복호화가 끝날 때까지 기다린 뒤 다음 단계로 진행합니다.

> 참고
>
> 이 단계는 Windows 11 같은 클라이언트 OS 대상입니다. Windows Server는 BitLocker 기능이 기본으로 설치되어 있지 않으므로, 기능을 직접 설치하지 않았다면 이 단계를 건너뜁니다.

### 절차
1. 관리자 권한으로 명령 프롬프트 또는 PowerShell을 엽니다.
2. `BitLocker` 상태를 확인합니다.

```cmd
manage-bde -status C:
```

3. 장치 암호화 자동 적용을 방지합니다.

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control\BitLocker" /v PreventDeviceEncryption /t REG_DWORD /d 1 /f
```

4. OS 디스크에 `BitLocker`가 사용 중이면 복호화를 시작합니다.

```cmd
manage-bde -off C:
```

5. 데이터 디스크가 암호화되어 있으면 같은 방식으로 복호화를 시작합니다.

```cmd
manage-bde -off D:
manage-bde -off E:
```

6. 각 디스크의 복호화가 완료될 때까지 상태를 반복 확인합니다.

```cmd
manage-bde -status C:
manage-bde -status D:
manage-bde -status E:
```

### 확인
- `BitLocker` 보호가 해제되었습니다.
- 암호화 비율이 `0%`인지 확인했습니다.

> 주의
>
> `manage-bde -off`는 보호를 일시 중지하는 것이 아니라 실제 복호화를 시작합니다. 복호화가 끝나기 전에는 스냅샷 생성 또는 이미지 캡처를 진행하지 않습니다.


<a id="step-3"></a>
## 3단계: 계정 정리 후 setup.cmd -GoldenImage 실행
**수행 계정/화면:** `인스턴스 콘솔` / `관리자 권한 CMD`

> 참고
>
> 이 이미지로 만든 인스턴스에서 직렬 콘솔을 쓰려면 Sysprep 전에 EMS를 켜 둡니다. EMS 설정은 Sysprep을 거쳐도 유지되어, 이 이미지로 만든 인스턴스의 `직렬 콘솔`에 `SAC>`가 나타납니다. 방법은 [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기 — 7단계](./04-create-windows-instance-from-iso-and-open-console.md#step-7)를 참고하세요.
>
> 이미지에 `RealTimeIsUniversal` 레지스트리 값을 넣었다면 이 이미지로 만들 시작 템플릿과 인스턴스의 `하드웨어 시계`를 `UTC` 로 둡니다. `자동`이면 Windows 를 현지 시각으로 켜서 9시간 빠른 시각으로 뜹니다. 자세한 내용은 [인스턴스 — 가상머신 시계](../../project/vm/instance/instance.md#가상머신-시계)를 참고하세요.

### 이미지에 남길 계정 정하기
이 이미지로 만든 인스턴스에는 이미지에 남긴 계정이나, 인스턴스를 만들 때 입력한 계정으로 로그인합니다.

- 이미지에 남긴 로컬 계정과 비밀번호는 이 이미지로 만든 모든 인스턴스에 똑같이 남습니다. 남길 계정만 두고 나머지는 지웁니다.
- 인스턴스를 만들 때 이미지에 있는 계정 이름을 입력하면, 그 인스턴스에서 그 계정의 비밀번호가 입력한 값으로 바뀝니다. 서비스 실행 계정처럼 비밀번호가 바뀌면 안 되는 계정은 이미지에 두지 않습니다.
- Windows Server는 설치할 때 쓴 `Administrator`가 켜져 있습니다. 켠 채로 이미지를 만들면 `Sysprep`이 `Administrator`의 비밀번호를 비웁니다. 이 이미지로 만든 인스턴스의 콘솔을 처음 연 사람이 새 비밀번호를 정하게 됩니다.
- 인스턴스를 만들 때마다 계정을 입력해 쓸 계획이면 `Administrator`를 끄고 이미지를 만듭니다. 관리자 권한 명령 프롬프트(cmd)에서 실행합니다. 지금 `Administrator`로 로그인해 있어도 이어서 진행할 수 있습니다.

  ```cmd
  net user Administrator /active:no
  ```

  `Administrator`를 끈 이미지에 다른 계정을 남기지 않았다면, 인스턴스를 만들 때 계정을 입력하지 않은 인스턴스에는 로그인할 계정이 없습니다.
- Windows 11·Windows 10은 `Administrator`가 꺼져 있고, 설치할 때 만든 계정이 이미지에 남습니다.

### 절차
1. Cloud:iA 웹에서 인스턴스를 `종료`하고 스냅샷을 만든 뒤 다시 `실행`합니다. `Sysprep` 전 상태를 남겨 두는 스냅샷입니다. 이 스냅샷으로는 이미지를 만들지 않고, 이미지를 다시 만들어야 할 때 이 스냅샷으로 `롤백`해 고쳐서 진행합니다. Windows Server 2025 평가판은 `Sysprep`을 한 번만 실행할 수 있으므로 이 스냅샷이 없으면 다시 설치해야 합니다.
2. Windows 업데이트를 마칩니다. 다시 시작하라는 업데이트가 있으면 Windows를 다시 시작합니다. 내려받기만 하고 설치하지 않은 업데이트가 있으면 `Sysprep`이 멈춥니다.
3. 관리자 권한 명령 프롬프트(cmd)에서 게스트 도구 CD로 옮겨 `setup.cmd -GoldenImage`를 실행합니다. CD 드라이브 문자가 `D:`가 아니면 바꿔 씁니다.

   ```cmd
   D:
   setup.cmd -GoldenImage
   ```

4. 스크립트가 다음을 차례로 합니다. 묻는 창은 없습니다.
   - 게스트 도구를 설치하거나 최신 판으로 맞춥니다.
   - 아래 [멈췄을 때](#step-3-stopped)의 항목에 걸리면 이유를 보이고 멈춥니다. 이때 디스크는 바뀌지 않습니다.
   - Windows가 켜진 지 10분이 지나지 않았으면 남은 시간만큼 기다립니다. Cloud:iA는 종료를 요청했거나 재부팅이 오래 걸린 인스턴스가 요청 뒤 10분 안에 꺼지면 장애로 보고 다시 켜는데, 다시 켜지면 이미지가 망가지기 때문입니다.
   - `C:` 바로 뒤에 있는 복구 파티션의 복구 환경(WinRE)을 `C:` 안으로 옮기고 그 파티션을 지웁니다. 그래야 이 이미지로 만든 인스턴스의 `C:`가 디스크 끝까지 늘어납니다.
   - Windows 11이 설치 때 비밀번호째 남긴 응답 파일(`C:\Windows\Panther\unattend-original.xml`)을 지웁니다.
   - `Sysprep`을 실행합니다. 끝나면 인스턴스가 꺼집니다. 보통 1~4분 걸립니다.
5. Cloud:iA 웹에서 인스턴스가 `종료됨`이 될 때까지 기다립니다. 잠시 `정지됨`으로 보였다가 바뀝니다. 이미지를 만들기 전까지 다시 `실행`하지 않습니다.

> 참고
>
> 복구 파티션을 옮기면 `C:`가 깨졌을 때 따로 뜨는 복구 환경이 없습니다. 이때는 스냅샷 `롤백`이나 설치 ISO로 복구합니다. 따로 뜨는 복구 환경이 꼭 필요하면 `setup.cmd -GoldenImage -KeepRecoveryPartition`으로 실행합니다. 이렇게 만든 이미지로 만든 인스턴스는 `C:`가 늘지 않아 [직접 늘려야](./23-grow-boot-disk.md#step-5) 합니다.

### 확인
- 인스턴스가 스스로 꺼져 `종료됨`이 되고, 다시 `실행 중`으로 바뀌지 않습니다.
- 진행 기록은 `C:\Program Files\CloudiA\GuestTools\logs\setup.log`에 남습니다. 인스턴스가 꺼지면서 명령 프롬프트 창이 끊기므로 창에 끝 문구가 보이지 않을 수 있습니다.

> 주의
>
> `Sysprep`이 끝난 인스턴스를 다시 켜면 Windows가 첫 설정을 진행해 일반화 상태가 사라집니다. 실수로 켰다면 1번에서 만든 스냅샷으로 `롤백`한 뒤 2번부터 다시 진행합니다. 남은 재무장 횟수가 있으면 `setup.cmd -GoldenImage`만 다시 실행해도 되지만 횟수가 한 번 더 줄고, Windows Server 2025 평가판은 다시 실행할 수 없습니다.

> 주의
>
> 같은 Windows에서 `Sysprep /generalize`를 실행할 수 있는 횟수에는 한도가 있습니다. 실행할 때마다 Windows 정품 인증 상태를 처음으로 되돌리는 재무장(rearm)이 한 번씩 쓰이기 때문입니다. 볼륨·리테일 라이선스 키를 쓴 Windows 10·11과 Windows Server 2012 이후 판은 1001번까지 실행할 수 있지만, 평가판(Evaluation)은 훨씬 적습니다. 새로 설치한 평가판의 남은 횟수는 Windows Server 2022 Standard가 6번, Windows Server 2025 Standard가 **1번**입니다. Windows Server 2025 평가판은 `Sysprep /generalize`를 한 번 실행하면 그 Windows에서 다시 실행할 수 없습니다.
>
> 이미지는 새로 설치한 Windows에서 만듭니다. 이미지로 만든 인스턴스를 고쳐 다시 이미지로 만드는 일을 반복하지 않습니다. 다시 만들어야 하면 1번에서 만든 `Sysprep` 전 스냅샷으로 `롤백`한 뒤 고쳐서 진행합니다. 롤백하면 남은 횟수도 그때 상태로 돌아갑니다.

### 남은 재무장 횟수 확인
관리자 권한 명령 프롬프트(cmd)에서 실행합니다.

```cmd
cscript //nologo %windir%\system32\slmgr.vbs /dlv
```

`Remaining Windows rearm count` 값이 남은 횟수입니다. `0`이면 이 Windows에서는 더 이상 `Sysprep /generalize`를 실행할 수 없습니다. `Description`에 `TIMEBASED_EVAL`이 보이면 평가판입니다.

<a id="step-3-stopped"></a>
### 멈췄을 때
`setup.cmd -GoldenImage`가 멈추면 창의 `ERROR` 줄과 `setup.log`를 봅니다.

| 창에 보이는 내용 | 원인 | 조치 |
|---|---|---|
| `An installer asked for a restart.` | 게스트 도구 설치 프로그램이 다시 시작을 요구했습니다. | Windows를 다시 시작한 뒤 3번부터 다시 실행합니다. |
| `Updates are waiting for a restart.` | 다시 시작해야 끝나는 업데이트가 있습니다. | Windows를 다시 시작한 뒤 3번부터 다시 실행합니다. |
| `BitLocker is on for C:` | `C:`가 암호화돼 있습니다. | [2단계](#step-2)대로 복호화를 끝낸 뒤 다시 실행합니다. |
| `Windows has no rearm left` | 재무장 횟수를 다 썼습니다. | 1번에서 만든 스냅샷으로 `롤백`하거나, 새로 설치한 Windows에서 다시 만듭니다. |
| `WinRE was not copied` 또는 `reagentc` 실패 | 복구 환경을 `C:` 안으로 옮기지 못했습니다. 복구 파티션은 그대로 두고 멈춥니다. | `setup.log`의 원인을 고친 뒤 다시 실행하거나, `-KeepRecoveryPartition`을 붙여 실행합니다. |
| `Sysprep failed` | `Sysprep`이 실패했습니다. | 아래 오류 로그를 봅니다. 일반화 도중 실패했으면 이 디스크로는 다시 할 수 없으니 1번에서 만든 스냅샷으로 `롤백`합니다. |

`Sysprep` 오류 로그의 끝은 관리자 권한 명령 프롬프트(cmd)에서 이렇게 봅니다.

```cmd
powershell -c "Get-Content C:\Windows\System32\Sysprep\Panther\setuperr.log -Tail 20"
```

| 로그에 보이는 내용 | 원인 | 조치 |
|---|---|---|
| `SLReArmWindows` 와 `0xc004d307` | 재무장 횟수를 다 썼습니다. | 새로 설치한 Windows에서 다시 만들거나, `Sysprep` 전 스냅샷으로 `롤백`한 뒤 진행합니다. |
| `BitLocker is on for the OS volume` 과 `0x80310039` | 시스템 드라이브가 BitLocker로 암호화돼 있습니다. | [2단계](#step-2)대로 복호화를 끝낸 뒤 다시 실행합니다. |
| `Failed to remove apps for the current user` 와 `0x80073cf2` | 한 계정에만 설치되거나 업데이트된 Microsoft Store 앱이 있습니다. Windows 10·11이 인터넷에 연결돼 있으면 Store가 로그인한 계정의 앱을 자동으로 업데이트해 이런 앱이 생깁니다. | 아래 명령으로 그 앱을 지운 뒤 다시 실행합니다. |

Store 앱 때문에 실패했으면 `setupact.log`에 `Package <패키지 이름> was installed for a user, but not provisioned for all users` 줄이 앱마다 남습니다. 관리자 권한 **PowerShell**에서 패키지 이름을 찾고, 찾은 이름마다 지웁니다. 이 실패는 일반화를 시작하기 전에 나므로 스냅샷으로 되돌리지 않고 다시 실행해도 됩니다.

```powershell
Select-String -Path C:\Windows\System32\Sysprep\Panther\setupact.log -Pattern 'not provisioned for all users'
Remove-AppxPackage -Package <패키지 이름> -AllUsers
```

`Sysprep`이 15분 넘게 진행 없이 멈춰 창을 닫았다면, 다시 실행하기 전에 관리자 권한 명령 프롬프트(cmd)에서 아래 값을 되돌립니다. 되돌리지 않으면 `Sysprep`이 다시 돌지 않습니다. 대개 내려받기만 한 업데이트 때문이므로 2번부터 다시 진행합니다.

```cmd
reg add HKLM\SYSTEM\Setup\Status\SysprepStatus /v GeneralizationState /t REG_DWORD /d 7 /f
```

<a id="step-4"></a>
## 4단계: 스냅샷과 이미지 생성으로 이어가기
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

Windows 인스턴스를 복제 가능한 상태로 준비했다면, 다음 문서로 이어서 스냅샷과 이미지를 생성합니다.

- [준비한 인스턴스를 이미지로 만들어 새 인스턴스 실행하기](./16-create-golden-image-from-snapshot.md)

### 권장 순서
1. 인스턴스가 `종료됨` 상태인지 확인합니다.
2. 인스턴스 스냅샷을 생성합니다. 이미지는 스냅샷에서만 만들 수 있습니다. 이미지는 `Sysprep` 뒤에 새로 만든 이 스냅샷으로 만듭니다. 3단계 1번에서 만든 `Sysprep` 전 스냅샷은 이미지로 쓰지 않습니다.
3. 스냅샷에서 이미지를 생성합니다.
4. 생성한 이미지를 `OS 이미지`로 선택해 새 인스턴스를 생성합니다.

### 이미지 확인
이미지를 만든 뒤 `스토리지 > 이미지`의 이미지 상세에 다음과 같이 표시됩니다.

| 항목 | 표시 | 설명 |
|---|---|---|
| `OS 유형` | 설치에 쓴 ISO의 OS (예: `Windows Server 2022`) | 원본 인스턴스의 OS 유형을 따릅니다. 이 이미지로 만든 인스턴스는 Windows용 장치 구성으로 만들어집니다. |
| `cloud-init` | `미확인` | cloud-init은 Linux 이미지에서만 판별합니다. |
| `Sysprep 일반화` | `일반화됨` | `속성` 상자에 표시됩니다. 이미지를 만든 직후에는 `확인 중`이나 `미확인`일 수 있습니다. |

준비가 끝난 이미지인지는 인스턴스 생성 화면에서 확인합니다. 이 이미지를 `OS 이미지`로 고르고 `사용자 계정`의 `사용자 이름`·`비밀번호` 칸이 열리면 준비된 이미지입니다. 칸이 막혀 있으면 칸 이름 옆 툴팁에서 이유를 봅니다. 이미지를 만든 직후에는 Cloud:iA가 아직 이미지를 확인하지 못해 막혀 있을 수 있으니 잠시 뒤 다시 엽니다.

<a id="first-boot"></a>
### 새 인스턴스의 첫 부팅에서 할 일
이 이미지로 만든 인스턴스를 처음 실행하면 Cloud:iA가 컴퓨터 이름(인스턴스 이름), 네트워크 설정(VPC 인터페이스는 DHCP, 호스트 망 인터페이스는 고정 IP), 인스턴스를 만들 때 입력한 계정·비밀번호·사용자 스크립트를 넣습니다. Windows 첫 설정 화면은 나오지 않습니다. 첫 실행은 다시 시작 한 번을 포함해 3분쯤 걸립니다. 언어·지역·키보드·시간대는 이미지의 설정을 따릅니다. EMS(직렬 콘솔) 설정도 남아 있습니다.

| 할 일 | 방법 |
|---|---|
| 로그인 | 인스턴스를 만들 때 입력한 계정이나 이미지에 남긴 계정으로 로그인합니다. 입력한 계정이 들어갔는지는 인스턴스 상세의 `사용자 계정 > 적용 상태`에서 볼 수 있습니다([적용 상태의 뜻](../../project/vm/instance/instance.md#windows-account-apply-status)). Windows Server에서 `Administrator`를 켠 채 만든 이미지는 로그인 화면에서 `Administrator`의 새 비밀번호를 정하라고 합니다. |
| IP 확인 | `ipconfig`의 IP가 인스턴스 상세의 IP와 같은지 봅니다. 다르면 네트워크 어댑터가 자동(DHCP)인지 확인합니다. 호스트 망 인터페이스이면 [IP 설정 도구](./04-create-windows-instance-from-iso-and-open-console.md#step-6-ip-tool)를 실행합니다. 이미지를 만든 인스턴스에서 입력한 고정 IP는 첫 실행이 지웁니다. |
| `C:` 드라이브 확인 | 부팅 디스크를 이미지보다 크게 만들었으면 첫 실행에서 `C:`가 디스크 끝까지 늘어납니다. `-KeepRecoveryPartition`으로 만든 이미지처럼 `C:` 뒤에 복구 파티션이 남은 이미지는 늘지 않으므로 [인스턴스 부팅 디스크 증설하기 — 5단계](./23-grow-boot-disk.md#step-5)대로 직접 늘립니다. |
| 시계 확인 | 시간대는 이미지에 남아 있어 따로 할 일이 없습니다. 작업 표시줄 시계가 한국 시각과 다르면 [시간대 바꾸기](./04-create-windows-instance-from-iso-and-open-console.md#step-5)와 인스턴스의 `하드웨어 시계` 설정([가상머신 시계](../../project/vm/instance/instance.md#가상머신-시계))을 확인합니다. |
| 관리자 계정 이름 변경(선택) | `Sysprep`이 관리자 계정 이름을 `Administrator`로 되돌리므로, 이름을 바꾸려면 인스턴스마다 첫 설정 뒤에 바꿉니다. 방법은 [Windows 인스턴스의 Administrator 계정 이름 바꾸기](./27-rename-windows-administrator-account.md)를 참고합니다. |

> 참고
>
> 처음 실행한 뒤에는 Cloud:iA가 게스트 설정을 바꾸지 않습니다. 비밀번호와 컴퓨터 이름은 게스트 안에서 바꾸고, IP는 인스턴스 편집에서 바꿉니다. 고정 IP를 쓰는 인터페이스나 호스트 망 인터페이스를 바꿨다면 인스턴스를 `종료`했다가 다시 `실행`한 뒤 [IP 설정 도구](./04-create-windows-instance-from-iso-and-open-console.md#step-6-ip-tool)로 넣습니다.
