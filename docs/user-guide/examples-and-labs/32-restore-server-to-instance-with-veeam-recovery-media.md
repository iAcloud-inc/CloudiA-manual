# Veeam 복구 미디어로 서버를 인스턴스에 복원하기

이 문서는 Veeam Backup & Replication(이하 VBR)에 백업해 둔 Linux 서버를 Veeam 복구 미디어로 빈 인스턴스에 통째로 복원하는 실습입니다. Cloud:iA의 백업 서버 기능은 사용하지 않고, 복구 미디어 ISO로 시작한 인스턴스에서 VBR의 백업을 디스크 단위로 복원합니다. 이미지 반입으로 옮길 수 없는 서버, 예를 들어 루트와 `/boot`가 서로 다른 디스크에 있거나 OS 디스크가 아닌 디스크에 LVM 볼륨이 있는 서버를 옮길 때 이 방법을 사용합니다.

- **복구 미디어**: Veeam이 제공하는 복원용 부팅 ISO 파일입니다. 이 ISO로 시작하면 백업을 디스크에 복원하는 화면이 실행됩니다.
- **BMR(Bare Metal Recovery)**: 빈 디스크에 파티션, 볼륨, 부트로더를 포함한 서버 전체를 복원하는 방식입니다.

## 사전 준비
- Cloud:iA 웹콘솔 접근 가능
- 관리자 계정(ISO 업로드 권한)과 프로젝트 계정(`project-owner`)으로 로그인 가능
- 옮길 서버가 Rocky Linux 또는 RHEL 계열임. 이 실습의 부팅 이미지(`dracut`)와 네트워크(`nmcli`) 명령은 이 계열을 기준으로 합니다.
- VBR에 옮길 서버의 백업이 있음. 이 실습은 Veeam Agent for Linux로 서버 전체(`Entire computer`)를 백업한 경우를 예로 듭니다. 백업을 만드는 방법은 Veeam 문서 [Veeam Agent Backup](https://helpcenter.veeam.com/docs/vbr/userguide/protect_comp.html?ver=13)을 참고합니다.
- VBR에서 복원할 수 있는 계정(`Veeam Backup Administrator` 또는 `Veeam Restore Operator` 역할)을 알고 있음
- 옮길 서버의 부팅 방식(`UEFI` 또는 `BIOS`), 디스크 구성과 크기, 로그인 계정을 알고 있음. 확인 방법은 [원본 서버 정보 확인](./31-import-veeam-backup-disk-as-image-and-move-server.md#step-1)을 참고합니다.
- ISO 파일과 인스턴스 디스크를 저장할 파일 기반 스토리지 도메인(`LOCAL`, `NFS`, `GFS2`, `CEPHFS`)이 있고, 가용 용량이 원본 디스크 크기의 합에 복구 미디어 ISO 크기(약 743MB)를 더한 값 이상임
- 프로젝트 디스크 할당량에 원본 디스크 크기의 합 이상의 여유가 있음
- 인스턴스에서 사용할 VPC·서브넷·보안그룹 준비. 인스턴스에서 백업 서버로 나가는 연결(TCP `10006`, `6162`, `2500-3300`)이 보안그룹 아웃바운드 규칙에 허용되어 있어야 합니다. 포트의 용도는 Veeam 문서 [Ports](https://helpcenter.veeam.com/docs/agentforlinux/userguide/used_ports.html)를 참고합니다.

## 개요
1. [복구 미디어 ISO 파일 받기](#step-1)
2. [복구 미디어 ISO 업로드](#step-2)
3. [복원할 인스턴스 생성](#step-3)
4. [복구 미디어 시작과 네트워크 설정](#step-4)
5. [VBR 백업 복원](#step-5)
6. [첫 부팅 전 정리](#step-6)
7. [복원한 디스크로 부팅과 네트워크 설정](#step-7)

<a id="step-1"></a>
## 1단계: 복구 미디어 ISO 파일 받기
**수행 계정/화면:** `작업 PC`

Veeam Agent for Linux 13으로 만든 백업은 13 버전 복구 미디어로 복원합니다.

### 절차
1. 작업 PC에서 다음 주소의 ISO 파일을 받습니다.

```
https://repository.veeam.com/backup/linux/agent/veeam-recovery-media/x64/veeam-recovery-amd64-13.0.0.iso
```

### 확인
- 작업 PC에 `veeam-recovery-amd64-13.0.0.iso` 파일이 저장됩니다. 크기는 약 743MB(779,091,968바이트)입니다.

> 💡 **참고:** Veeam Agent for Linux가 설치된 서버에서는 `veeamconfig downloadiso --output <저장할 디렉터리>` 명령으로도 복구 미디어를 받을 수 있습니다. 자세한 내용은 Veeam 문서 [Recovery Media](https://helpcenter.veeam.com/docs/agentforlinux/userguide/recovery_media.html)를 참고합니다.

<a id="step-2"></a>
## 2단계: 복구 미디어 ISO 업로드
**수행 계정/화면:** `관리자 계정` / `관리자 영역 > 스토리지 > ISO`

### 절차
1. `스토리지 > ISO`에서 `업로드`를 클릭합니다.
2. `스토리지 도메인`을 선택합니다.
3. `ISO` 항목에서 앞 단계에서 받은 ISO 파일을 선택합니다.
4. `OS 타입`에서 복원할 서버의 운영체제(예: `Rocky Linux 9`)를 선택합니다. 이 ISO로 만드는 인스턴스의 OS 타입이 이 값을 따릅니다.
5. `업로드`를 클릭합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 스토리지 도메인 | `GFS2-SD` |
| ISO 파일 | `veeam-recovery-amd64-13.0.0.iso` |
| OS 타입 | `Rocky Linux 9` |

### 확인
- ISO 목록에 `veeam-recovery-amd64-13.0.0`이 추가되고, `OS 타입`이 `Rocky Linux 9`로 표시됩니다.

> 💡 **참고:** ISO 업로드 화면의 항목과 동작은 [Rocky Linux ISO 업로드 후 VM 설치](./20-install-rocky-instance-from-iso.md#step-1)를 참고합니다.

<a id="step-3"></a>
## 3단계: 복원할 인스턴스 생성
**수행 계정/화면:** `프로젝트 계정` / `가상머신 > 인스턴스`

복원 대상이 될 빈 디스크를 가진 인스턴스를 만듭니다. `ISO 파일` 설치 유형의 인스턴스는 실행 중에 편집할 수 없으므로, 복원한 뒤 운영할 스펙으로 생성합니다.

### 절차
1. `생성`을 클릭합니다. 생성 화면 맨 위 `생성 방식`에서 `직접 설정`을 고릅니다.
2. `기본 정보` 섹션에서 인스턴스 이름을 입력합니다.
3. `설치 유형`에서 `ISO 파일`을 선택하고, 앞 단계에서 업로드한 복구 미디어 ISO를 선택합니다.
4. `설치 유형` 아래 `부팅 디스크 크기`를 원본 서버의 OS 디스크 크기 이상으로 입력합니다. `ISO 파일` 설치 유형의 부팅 디스크는 15GB 이상이어야 하므로, 원본 OS 디스크가 15GB보다 작으면 `15`를 입력합니다.
5. `인스턴스 구성`에서 스펙을 입력합니다.
6. `네트워크 인터페이스 구성` 섹션에서 `VPC`를 선택하고 `인터페이스`의 `추가`를 클릭합니다. `인터페이스 추가` 창에서 `서브넷`과 `보안그룹`을 선택하고, `내부 IP 주소`는 `자동 할당`을 선택한 뒤 `추가`를 클릭합니다.
7. `사용자 계정` 섹션은 비워 둡니다. 복원한 서버에는 원본 서버의 계정이 그대로 있습니다.
8. `고급 설정` 섹션의 머리줄을 클릭해 펼치고, `부팅·보안`의 `부팅 펌웨어`에서 원본 서버의 부팅 방식(`UEFI` 또는 `BIOS`)을 선택합니다.
9. 오른쪽 `생성 단계` 아래의 `생성`을 클릭합니다. 확인 창 `인스턴스 생성`이 열리면 입력 요약을 확인하고 창의 `생성`을 클릭합니다.
10. 인스턴스 목록에서 만든 인스턴스의 상태가 `종료됨`으로 바뀌면 인스턴스를 선택하고 `실행`을 클릭합니다. 확인 창에서 `실행`을 클릭합니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| 인스턴스 이름 | `app-server-02` |
| 설치 유형 | `ISO 파일` |
| ISO 파일 | `veeam-recovery-amd64-13.0.0` |
| 인스턴스 타입 | `t2.medium` |
| 부팅 디스크 크기 | `40 GB` |
| VPC | `example-vpc` |
| 인터페이스 서브넷 | `example-public-subnet-001` |
| 인터페이스 내부 IP 주소 | `자동 할당` |
| 인터페이스 보안그룹 | `example-vpc-default-sg` |
| 부팅 펌웨어 | `UEFI` |

### 확인
- 인스턴스 상태가 `실행 중`으로 전환됩니다.
- 인스턴스 상세 `네트워크 인터페이스` 탭에 배정된 `IP 주소`가 표시됩니다. 다음 단계에서 이 주소를 사용합니다.

> ⚠️ **주의:** 부팅 펌웨어는 인스턴스를 생성할 때만 지정할 수 있습니다. 원본과 다른 값을 선택하면 복원한 OS가 부팅하지 않으므로, 원본과 같은 값을 선택했는지 생성 전에 다시 확인합니다.

> 💡 **참고:** 원본 서버에 OS 디스크 외의 디스크가 있으면 `스토리지` 섹션의 `블록`에서 원본 디스크와 같거나 큰 블록을 함께 연결합니다. 복원할 때 원본 디스크마다 대상 디스크를 하나씩 지정합니다.

<a id="step-4"></a>
## 4단계: 복구 미디어 시작과 네트워크 설정
**수행 계정/화면:** `프로젝트 계정` / `인스턴스 콘솔`

복구 미디어는 인스턴스의 빈 디스크 대신 ISO로 시작합니다. 복구 미디어가 VBR에 접속하려면 Cloud:iA가 배정한 IP가 있어야 합니다. 복구 미디어의 네트워크가 자동(DHCP)이면 VPC의 DHCP 서버에서 이 IP를 받습니다. IP를 받지 못했거나 VBR에 접속되지 않으면 아래 5~9번으로 IP를 직접 설정합니다.

### 절차
1. 인스턴스 상세 `네트워크 인터페이스` 탭에서 `IP 주소`, `기본 게이트웨이`, `DNS 서버`를 확인합니다. 서브넷 상세의 `IP / CIDR`에서 접두사 길이(예: `/24`)를 확인합니다.
2. 인스턴스 상세에서 `콘솔`을 클릭하고 메뉴에서 `그래픽 콘솔`을 선택합니다.
3. 복구 미디어가 시작되면 `SSH server autostart` 화면이 잠시 표시된 뒤 `SSH Connection Info` 화면으로 바뀝니다. `Continue`를 선택합니다.
4. 사용권 동의 화면에서 `Space` 키로 첫 번째 항목을 선택하고, `Tab` 키로 두 번째 항목으로 옮겨 `Space` 키로 선택합니다. 두 항목을 모두 선택하면 `Continue`가 표시되므로 `Tab` 키로 옮겨 `Enter` 키를 누릅니다.
5. 메인 메뉴에서 `Configure network`를 선택합니다.
6. `Edit a connection`을 선택하고, 연결 목록에서 인스턴스의 네트워크 연결(예: `Wired connection 1`)을 선택합니다.
7. `IPv4 CONFIGURATION`을 `Manual`로 바꾸고, `Addresses`에 배정된 IP 주소와 서브넷 접두사 길이를, `Gateway`와 `DNS servers`에 확인한 기본 게이트웨이와 DNS 서버를 입력한 뒤 `OK`를 선택합니다.
8. `Esc` 키를 눌러 NetworkManager 메뉴로 돌아가 `Activate a connection`을 선택합니다. 그 연결에서 `Deactivate`를 선택해 비활성화한 뒤, 다시 `Activate`를 선택해 활성화합니다.
9. `Esc` 키를 두 번 눌러 복구 미디어의 메인 메뉴로 돌아갑니다. 한 번 누르면 NetworkManager 메뉴로 돌아갑니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| Addresses | `10.0.1.30/24` |
| Gateway | `10.0.1.1` |
| DNS servers | `10.0.0.2` |

### 확인
- 메인 메뉴에 `Restore volumes`, `Restore files`, `Configure network`, `Exit to shell`, `Reboot`, `Shutdown`이 표시됩니다.

> 💡 **참고:** 복구 미디어는 메모리에서만 동작하므로 인스턴스를 다시 시작하면 네트워크 설정이 사라집니다. 이때는 이 단계를 다시 수행합니다.

<a id="step-5"></a>
## 5단계: VBR 백업 복원
**수행 계정/화면:** `프로젝트 계정` / `인스턴스 콘솔`

### 절차
1. 메인 메뉴에서 `Restore volumes`를 선택합니다.
2. 백업 위치를 고르는 `SELECT BACKUP LOCATION` 화면에서 `Add Veeam backup repository`를 선택합니다.
3. `Address`에 VBR 주소를 입력하고, `Port`는 `10006`으로 둡니다. 인증 방식은 기본값인 `Recovery token` 대신 `Login and password`를 선택하고, `Login`과 `Password`에 VBR 계정과 비밀번호를 입력합니다. 도메인 계정이 아니면 `Domain`은 비워 둡니다. 입력을 마치면 `Enter` 키를 눌러 연결합니다.
4. 인증서 확인 창이 표시되면 창의 지문이 백업 서버의 `인증서 지문`과 같은지 확인합니다. 백업 서버의 `인증서 지문`은 관리자 영역 `스토리지 > 백업 서버` 상세에 있습니다. 창의 초점이 `Decline`에 있으므로 `←` 키로 `Accept`로 옮긴 뒤 `Enter` 키를 누릅니다.
5. 백업 목록(`IMPORTED BACKUPS`)에서 옮길 서버의 백업을 선택하고, 복원할 복원 지점을 선택합니다. `Hostname` 열에서 옮길 서버의 호스트 이름을 찾습니다. Cloud:iA 인스턴스 백업으로 만든 백업은 `cloudia-vm<인스턴스 ID> - <등록 주소>` 이름으로 표시됩니다. 복원 지점의 시각은 UTC로 표시되므로 한국 시각보다 9시간 이릅니다.
6. 디스크 매핑 화면에서 `Tab` 키로 `IN BACKUP` 창으로 옮기고, 원본 서버의 OS 디스크(예: `sda`)를 선택한 뒤 `Enter` 키를 누릅니다.
7. 메뉴에서 `Restore to...`를 선택하고, 인스턴스의 디스크(예: `sda`)를 선택한 뒤 `Enter` 키를 누릅니다.
8. 원본 서버에 디스크가 둘 이상이면 나머지 디스크도 같은 방법으로 지정합니다. `IN BACKUP` 창에서 원본 디스크(예: `sdb`)를 선택하고, `Restore to...`로 그 디스크와 같거나 큰 인스턴스 디스크(예: `sdb`)를 지정합니다.
9. `CURRENT SYSTEM` 창의 `Restore` 열에서 원본의 모든 디스크가 인스턴스 디스크에 하나씩 지정되었는지 확인하고 `S` 키를 누릅니다.
10. 복원 요약을 확인하고 `Enter` 키를 눌러 복원을 시작합니다.
11. 복원이 끝날 때까지 기다립니다.

### 입력 예시
| 항목 | 값 |
|---|---|
| Address | `192.168.10.50` |
| Port | `10006` |
| Login | `backupadmin` |
| 백업 | `app-server-01` |
| 복원 지점 | 가장 최근 시점 |
| 디스크 매핑 | 백업의 `sda` → 인스턴스의 `sda` |
| 디스크 매핑(데이터 디스크가 있을 때) | 백업의 `sdb` → 인스턴스의 `sdb` |

### 확인
- 복원 진행 화면에 볼륨별 복원 결과가 표시되고, 볼륨과 부트로더 복원이 성공으로 끝납니다.

> 💡 **참고:** `BIOS`로 만든 인스턴스에서는 복원 결과에 `Restoring efi` 오류가 표시되고 복원 상태가 `Warning`으로 표시될 수 있습니다. 복구 미디어에서 EFI 부팅 항목을 등록하지 못했다는 뜻이며, `BIOS` 부팅에는 쓰이지 않으므로 다른 볼륨과 `Restoring bootloader`가 성공했으면 복원은 끝난 것입니다.

<a id="step-6"></a>
## 6단계: 첫 부팅 전 정리
**수행 계정/화면:** `프로젝트 계정` / `인스턴스 콘솔`(복구 미디어 셸)

복원한 디스크에는 원본 서버의 설정이 그대로 들어 있습니다. 원본 하드웨어에 맞춰진 다음 설정을 정리해야 인스턴스에서 부팅합니다.

- 부팅 이미지(initramfs)에 인스턴스 디스크용 드라이버(virtio)가 없을 수 있습니다.
- LVM 장치 목록 파일(`/etc/lvm/devices/system.devices`)이 원본 디스크를 가리키고 있어, 인스턴스 디스크의 루트 볼륨을 찾지 못합니다.
- `/etc/fstab`에 복원하지 않은 디스크나 네트워크 저장소 항목이 남아 있으면 부팅이 멈춥니다.

### 절차
1. 메인 메뉴에서 `Exit to shell`을 선택합니다.
2. 다음 명령으로 복원한 파티션과 LVM 볼륨을 확인합니다. 복구 미디어 셸에서 `sudo`를 실행하면 `unable to resolve host veeam-recovery-iso` 경고가 표시되지만 명령은 실행됩니다.

```bash
sudo vgchange -ay
lsblk -f
```

3. 복원한 루트를 마운트합니다. 장치 이름은 앞 명령의 출력에 맞춰 바꾸고, `/boot/efi`로 쓰던 파티션이 없으면 그 줄은 실행하지 않습니다. 다음 예시는 Rocky Linux 9를 `UEFI`로 기본 설치한 서버(`sda1`이 `/boot/efi`, `sda2`가 `/boot`, 볼륨 그룹 `rl`의 `root`가 루트)입니다.

```bash
sudo mkdir -p /mnt/r
sudo mount /dev/rl/root /mnt/r
sudo mount /dev/sda2 /mnt/r/boot
sudo mount /dev/sda1 /mnt/r/boot/efi
for d in dev proc sys run; do sudo mount --bind /$d /mnt/r/$d; done
```

LVM을 쓰지 않는 서버는 루트 파티션을 바로 마운트합니다. 다음 예시는 Rocky Linux 9 클라우드 이미지로 만든 서버(`sda2`가 `/boot/efi`, `sda3`이 `/boot`, `sda4`가 루트)입니다.

```bash
sudo mkdir -p /mnt/r
sudo mount /dev/sda4 /mnt/r
sudo mount /dev/sda3 /mnt/r/boot
sudo mount /dev/sda2 /mnt/r/boot/efi
for d in dev proc sys run; do sudo mount --bind /$d /mnt/r/$d; done
```

4. LVM 장치 목록 파일을 옮겨 두고, virtio 드라이버를 넣어 부팅 이미지를 다시 만듭니다.

```bash
sudo mv /mnt/r/etc/lvm/devices/system.devices /mnt/r/root/system.devices.orig
sudo chroot /mnt/r dracut --regenerate-all --force --no-hostonly \
  --add-drivers "virtio_scsi virtio_blk virtio_pci virtio_net"
```

5. `/etc/fstab`을 열어 복원하지 않은 디스크와 네트워크 저장소의 항목 앞에 `#`을 붙이고 저장합니다.

```bash
sudo chroot /mnt/r vi /etc/fstab
```

6. 마운트를 해제하고 인스턴스를 다시 시작합니다.

```bash
sudo umount -R /mnt/r
sudo reboot
```

### 확인
- LVM 장치 목록 파일을 옮기는 `mv` 명령이 오류 없이 끝납니다. `No such file or directory`가 표시되면 원본 서버에 LVM 장치 목록 파일이 없었던 것이므로 그대로 진행합니다.
- `dracut` 명령이 오류 없이 끝납니다.

<a id="step-7"></a>
## 7단계: 복원한 디스크로 부팅과 네트워크 설정
**수행 계정/화면:** `프로젝트 계정` / `인스턴스 콘솔`

`ISO 파일` 설치 유형의 인스턴스는 부팅 순서가 부팅 디스크 1, 복구 미디어 ISO 2로 정해져 있습니다. 부팅 디스크에 OS가 복원되었으므로 다시 시작하면 복원한 OS로 부팅합니다. 원본 서버의 네트워크 설정은 원본의 네트워크 장치에 맞춰져 있으므로 새로 설정합니다.

### 절차
1. 그래픽 콘솔에서 원본 서버의 로그인 화면이 표시되면 원본 서버의 계정으로 로그인합니다.
2. 다음 명령으로 네트워크 장치 이름(예: `enp1s0`, `eth0`)을 확인합니다.

```bash
nmcli device status
```

3. 확인한 장치에 새 연결을 만들고 활성화합니다. 다음 예시의 장치 이름은 앞에서 확인한 값으로 바꿉니다. 자동(DHCP) 연결이라 Cloud:iA가 배정한 IP를 받습니다.

```bash
sudo nmcli con add type ethernet ifname enp1s0 con-name cloudia ipv4.method auto
sudo nmcli con up cloudia
```

연결이 활성화되지 않으면 IP를 직접 넣습니다. IP 주소와 접두사 길이, 게이트웨이, DNS 서버는 [4단계](#step-4)에서 확인한 값으로 바꿉니다.

```bash
sudo nmcli con mod cloudia ipv4.method manual ipv4.addresses 10.0.1.30/24 \
  ipv4.gateway 10.0.1.1 ipv4.dns 10.0.0.2
sudo nmcli con up cloudia
```

4. 다음 명령으로 시작에 실패한 서비스를 확인합니다. 원본 서버의 하드웨어 관리 에이전트처럼 인스턴스에서 쓰지 않는 서비스는 `sudo systemctl disable --now <서비스 이름>`으로 중지하고 자동 시작을 해제합니다.

```bash
systemctl --failed
```

### 확인
- 원본 서버의 호스트 이름이 표시된 로그인 화면이 나타나고, 원본 서버의 계정으로 로그인됩니다.
- `ip -4 addr show enp1s0`(장치 이름은 확인한 이름으로 바꿉니다)에 Cloud:iA가 배정한 IP 주소가 표시되고, 게이트웨이로 보낸 `ping`에 응답이 옵니다.
- 원본 서버에서 운영하던 서비스가 정상 동작합니다.

> 💡 **참고:** 복원한 인스턴스는 원본 서버와 같은 호스트 이름과 설정으로 시작합니다. 원본 서버를 계속 운영하는 동안에는 두 서버가 같은 주소나 이름으로 외부 시스템에 접속하지 않도록, 원본을 멈춘 뒤 서비스를 전환합니다.

> 💡 **참고:** 복구 미디어 ISO는 복원한 뒤에도 인스턴스의 `CD/DVD`에 연결되어 있습니다. 더 쓰지 않으면 인스턴스 상세 `인스턴스 구성 요소 > 디스크 및 CD/DVD`에서 연결을 해제합니다.
