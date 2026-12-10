# 파일 시스템으로 인스턴스 간 공유 볼륨 구성

이 문서는 `NFS` 파일 시스템을 만들고 인스턴스 2대에 마운트해 공유 데이터를 확인하는 실습입니다. 게스트 OS에 `NFS` 클라이언트 패키지가 없으면 자동 마운트가 완료되지 않을 수 있으므로, 패키지 설치와 `/etc/fstab` 적용 절차도 함께 설명합니다.

## 사전 준비
- Cloud:iA 웹콘솔 접근 가능
- 프로젝트 계정(`project-owner`)으로 로그인 가능
- Linux 인스턴스 2대의 상태가 `종료됨`

## 개요
1. [NFS 파일 시스템 생성](#step-1)
2. [인스턴스에 NFS 연결](#step-2)
3. [게스트 OS에 NFS 패키지 설치 및 fstab 적용](#step-3)
4. [공유 데이터와 마운트 상태 확인](#step-4)

<a id="step-1"></a>
## 1단계: NFS 파일 시스템 생성
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. `스토리지 > 파일 시스템`에서 `생성`을 클릭합니다.
2. 이름, 타입 `NFS`, 크기, `NFS 쓰기 방식`(기본 `동기`)을 입력하고 `스토리지 도메인`을 선택합니다.
3. `VPC`, `서브넷`을 선택하고, 추가 규칙이 필요할 때만 `추가 보안그룹`을 고릅니다. NFS 마운트용 보안그룹은 자동으로 만들어집니다.
4. (선택) `사용자 계정` 섹션에서 NFS 서버 로그인 계정을 지정합니다. `사용자 이름`(비우면 `cloudia`)·비밀번호·SSH 키는 모두 선택 입력입니다. 비밀번호와 SSH 키를 둘 다 비우면 계정은 만들어지지만 로그인할 수 없습니다. 이 실습은 마운트만 확인하므로 그대로 두어도 됩니다.
5. `생성`을 클릭합니다.

> ℹ️ NFS 서버 VM에 직접 로그인(SSH)해야 하는 경우에만 위 사용자 계정을 지정하십시오. 자세한 규칙은 [스토리지 > 파일 시스템 - `NFS` 타입 사용자 계정](../../project/storage/file-system/file-system.md#nfs-타입-사용자-계정-선택)을 참고합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 이름 | `example-fs-nfs-001` |
| 타입 | `NFS` |
| 크기 | `20 GB` |
| NFS 쓰기 방식 | `동기` |
| 스토리지 도메인 | `NFS-SD` |
| VPC | `example-vpc` |
| 서브넷 | `example-subnet-001` |
| 추가 보안그룹(선택) | 선택 안 함 |

### 확인
- 파일 시스템 목록에 `example-fs-nfs-001`이 표시됩니다.
- 상세에서 NFS 네트워크 정보가 확인됩니다.

<a id="step-2"></a>
## 2단계: 인스턴스에 NFS 연결
**수행 계정/화면:** `프로젝트 계정` / `프로젝트 페이지`

### 절차
1. 종료된 `example-vm-nfs-01`, `example-vm-nfs-02` 인스턴스 편집으로 이동합니다.
2. `스토리지` 섹션의 `파일 시스템`에서 `추가`를 클릭하고 NFS를 고릅니다.
3. 각 인스턴스에서 `마운트 포인트`를 입력해 `추가`하고, 오른쪽 `편집 단계` 아래의 `편집`을 클릭합니다.
4. 각 인스턴스를 실행합니다. 

### 입력 예시
| 항목 | 값 |
|---|---|
| 파일 시스템 | `example-fs-nfs-001` |
| 인스턴스1 마운트 포인트 | `/mnt/shared-nfs` |
| 인스턴스2 마운트 포인트 | `/mnt/shared-nfs` |

> 참고
>
> 선택 목록에서 NFS가 비활성으로 보이고 이름 뒤에 `VPC: <VPC 이름>`이 붙어 있으면, 그 NFS가 인스턴스와 다른 VPC에 묶여 있는 것입니다. 인스턴스와 같은 VPC로 만든 NFS를 고릅니다.

### 확인
- 인스턴스 상세 `연결된 리소스 > 파일 시스템`에 NFS가 표시됩니다.

<a id="step-3"></a>
## 3단계: 게스트 OS에 NFS 패키지 설치 및 fstab 적용
**수행 계정/화면:** `인스턴스 콘솔(2대)` / `터미널`

> 중요
>
> Cloud:iA가 파일 시스템 연결 정보를 `/etc/fstab`에 기록해도, 게스트 OS에 `NFS` 클라이언트 패키지가 없으면 자동 마운트가 완료되지 않을 수 있습니다. 이 경우 패키지를 설치한 뒤 `mount -a`로 기존 `fstab` 항목을 적용합니다.

### 절차
1. 각 인스턴스에서 `/etc/fstab`에 NFS 마운트 경로가 기록되어 있는지 확인합니다.
2. 각 인스턴스의 Linux 배포판에 맞는 `NFS` 클라이언트 패키지를 설치합니다.
3. `mount -a`를 실행해 `/etc/fstab`의 기존 NFS 항목을 적용합니다.
4. `findmnt`, `mount`, `df -hT`로 마운트 상태를 확인합니다.

### 배포판별 패키지 설치 명령
| 게스트 OS | 확인 명령 | 설치 명령 |
|---|---|---|
| Rocky Linux / RHEL 계열 | `rpm -q nfs-utils` | `sudo dnf install -y nfs-utils` |
| Ubuntu | `dpkg -l nfs-common` | `sudo apt-get update && sudo apt-get install -y nfs-common` |

### 적용 예시
`Rocky Linux` 또는 `RHEL` 계열:

```bash
grep '/mnt/shared-nfs' /etc/fstab
rpm -q nfs-utils || sudo dnf install -y nfs-utils
sudo mount -a
findmnt /mnt/shared-nfs
mount | grep /mnt/shared-nfs
df -hT | grep shared-nfs
```

`Ubuntu`:

```bash
grep '/mnt/shared-nfs' /etc/fstab
dpkg -l nfs-common || true
sudo apt-get update
sudo apt-get install -y nfs-common
sudo mount -a
findmnt /mnt/shared-nfs
mount | grep /mnt/shared-nfs
df -hT | grep shared-nfs
```

### 확인
- `/etc/fstab`에 NFS 마운트 경로가 기록되어 있습니다.
- `findmnt /mnt/shared-nfs` 결과가 표시됩니다.
- `df -hT` 결과에 NFS 파일 시스템이 보입니다.

<a id="step-4"></a>
## 4단계: 공유 데이터와 마운트 상태 확인
**수행 계정/화면:** `인스턴스 콘솔(2대)` / `터미널`

### 절차
1. 인스턴스1에서 테스트 파일을 생성합니다.
2. 인스턴스2에서 동일 경로의 파일을 확인합니다.
3. 두 인스턴스에서 `df -hT` 출력으로 동일 NFS 마운트 정보를 다시 확인합니다.

### 입력 예시
| 항목 | 값                                                                              |
|---|--------------------------------------------------------------------------------|
| 인스턴스1 파일 생성 | `echo "hello nfs" \| sudo tee /mnt/shared-nfs/example.txt`                     |
| 인스턴스2 파일 확인 | `cat /mnt/shared-nfs/example.txt`                                              |
| 용량 확인 | `df -hT \| grep shared-nfs` |

### 확인
- 인스턴스2에서 인스턴스1이 만든 파일이 조회됩니다.
- `df -hT`에 동일 NFS 마운트가 표시됩니다.

> 참고
>
> `mount -a` 이후에도 마운트가 되지 않으면 다음 항목을 함께 확인합니다.
>
> - 파일 시스템 상세 `네트워크 인터페이스` 탭의 `보안그룹`에 자동으로 만들어진 NFS용 보안그룹이 붙어 있는지
> - 인스턴스와 파일 시스템이 같은 VPC 또는 통신 가능한 네트워크에 있는지
> - 인스턴스 상세의 `연결된 리소스 > 파일 시스템`에 NFS가 정상 표시되는지
