# Cloud:iA 매뉴얼

# Cloud:iA 소개

Cloud:iA는 조직이 자체 데이터센터 내에 프라이빗 클라우드 환경을 구축할 수 있도록 하는 엔터프라이즈급 IaaS 솔루션입니다. Linux 커널 기반 가상화 기술과 오픈 표준을 활용하여 AI 컴퓨팅을 포함한 다양한 워크로드를 최적화하며, 효율적인 AI 서비스 배포를 위한 GPU/NPU 가상화를 제공합니다.

## 주요 기능
- 소프트웨어 정의 네트워킹(SDN): 고급 SDN 기술로 네트워크 유연성과 자동화를 향상합니다.
- 고성능 스토리지: 까다로운 워크로드를 처리할 수 있는 효율적이고 확장 가능한 스토리지 솔루션을 제공합니다.
- AI 워크로드 최적화: 인공지능·머신러닝 워크로드에 최적화된 환경을 제공합니다.
- GPU/NPU 가상화: 하드웨어 가속 컴퓨팅을 통해 효율적인 AI 서비스 배포를 지원합니다.

이러한 기능을 통합해 Cloud:iA는 고성능과 높은 신뢰성을 갖춘 엔터프라이즈용 IaaS 플랫폼을 제공하여 조직의 클라우드 인프라 관리를 효율화합니다.

## v1.7.0 주요 변경
- **쿠버네티스 클러스터 생성 실패 복구와 구성 맞추기**: `생성 실패` 상태의 클러스터를 지우지 않고 `이어서 만들기`로 모자란 컨트롤 플레인만 채우거나, `처음부터 다시 만들기`로 저장된 설정대로 다시 만듭니다. 클러스터가 컨트롤 플레인 목표 수를 기억해 목록에 `정상/목표`로 표시하고, 수가 어긋나면 상세 화면의 `구성 맞추기`로 고아 노드·유령 etcd 멤버를 정리하고 목표 수를 맞춥니다. 스토리지 도메인을 자동으로 고른 클러스터는 컨트롤 플레인 VM 을 실행하지 못하면 다음 순위 스토리지 도메인으로 다시 만듭니다. [생성 실패 복구](docs/project/kubernetes/cluster/cluster.md#생성-실패-복구), [구성 맞추기](docs/project/kubernetes/cluster/cluster.md#구성-맞추기), [디스크 및 스토리지 도메인](docs/project/kubernetes/cluster/cluster.md#디스크-및-스토리지-도메인) 참고.

## v1.6.2 주요 변경
- **라이브 마이그레이션 데이터를 내부망으로 전송**: 라이브 마이그레이션 데이터를 기본으로 내부망에 실어 보냅니다. 대상 노드의 내부망 경로를 쓸 수 없으면 마이그레이션을 시작하지 않고 알려 주며, 메모리가 커서 제한 시간 안에 끝나지 않을 것으로 보이는 인스턴스는 콜드 마이그레이션만 허용합니다. 노드 유지관리 모드의 대피는 내부망 경로를 쓸 수 없으면 관리망으로, 라이브 마이그레이션에 실패하면 같은 대상 노드로 콜드 마이그레이션해 이어 갑니다. [인스턴스 마이그레이션](docs/administrator/host-machine/compute-node/compute-node.md#인스턴스-마이그레이션), [유지관리 모드](docs/administrator/host-machine/machine/machine.md#유지관리-모드) 참고.

## v1.6.0 주요 변경
- **노드 유지관리 모드**: 관리자 `물리 머신 > 노드`에서 노드를 클러스터에서 잠시 떼어내 점검할 수 있습니다. 진입하면 그 노드의 인스턴스를 다른 노드로 옮기고, 점검이 끝나면 복귀 검증을 거쳐 되돌립니다. [유지관리 모드](docs/administrator/host-machine/machine/machine.md#유지관리-모드) 참고.
- **ISO 업로드 시 OS 타입 자동 입력**: ISO 파일을 선택하면 `OS 타입`이 자동으로 채워집니다. 판별할 수 없는 ISO는 비어 있으며 직접 선택합니다. [ISO 업로드](docs/administrator/storage/iso/iso.md#iso-업로드) 참고.
- **쿠버네티스 클러스터 업그레이드**: 클러스터 상세의 **버전** 항목 옆 `업그레이드` 버튼으로 컨트롤 플레인·워커를 순차 교체해 상위 버전으로 올릴 수 있습니다. [클러스터 업그레이드](docs/project/kubernetes/cluster/cluster.md#클러스터-업그레이드) 참고. 제공 버전은 `1.36`, `1.37` 입니다.
- **레지스트리 신뢰**: 사설·사용자 레지스트리의 CA 를 클러스터 노드에 신뢰 등록하고 노드별 적용 현황을 확인할 수 있습니다. [레지스트리 신뢰](docs/project/kubernetes/cluster/cluster.md#레지스트리-신뢰) 참고.
- **클러스터 파일 시스템 연결/해제**: 클러스터 상세 스토리지 섹션에서 파일 시스템을 연결·해제합니다. 연결된 파일 시스템은 해제 전까지 삭제할 수 없습니다. [스토리지](docs/project/kubernetes/cluster/cluster.md#스토리지) 참고.
- **관리 쿠버네티스 레지스트리 관리**: 관리자 `쿠버네티스 > 레지스트리`에서 레지스트리를 생성·삭제하고 전원을 제어합니다. [쿠버네티스 레지스트리](docs/administrator/repository/registry/registry.md) 참고. v1.7.0 부터는 `저장소 > 쿠버네티스 레지스트리`에 있습니다.

## v1.5.0 주요 변경
- **스냅샷 사용성 개선**: 독립 `스토리지 > 스냅샷` 메뉴가 제거되었습니다. 블록 스냅샷은 [블록 상세](docs/project/storage/block/block.md#블록-스냅샷), 인스턴스 스냅샷·이미지 생성은 [인스턴스 상세](docs/project/vm/instance/instance.md#인스턴스-스냅샷)에서 관리합니다.
- **스토리지 마이그레이션**: 디스크(부팅 디스크·블록)를 다른 스토리지 도메인으로 이동하는 기능(콜드/라이브). [블록](docs/project/storage/block/block.md#블록-스토리지-마이그레이션) / [인스턴스](docs/project/vm/instance/instance.md#스토리지-마이그레이션) 참고.
- **NFS 사용자 계정**: NFS 파일 시스템 생성 시 사용자 계정(계정명·비밀번호·SSH 키, 모두 선택)을 지정할 수 있으며, 고정 기본 비밀번호는 제거되었습니다. [파일 시스템](docs/project/storage/file-system/file-system.md#nfs-타입-사용자-계정-선택) 참고.

## 관리자 매뉴얼

- **대시보드**
  - [전체](docs/administrator/dashboard/total-dashboard/total-dashboard.md)
  - [컴퓨트 노드](docs/administrator/dashboard/compute-dashboard/compute-dashboard.md)
  - [네트워크 노드](docs/administrator/dashboard/network-dashboard/network-dashboard.md)
- **물리머신**
  - [노드](docs/administrator/host-machine/machine/machine.md)
  - [노드 그룹](docs/administrator/host-machine/machine-group/machine-group.md)
  - [컴퓨트 노드](docs/administrator/host-machine/compute-node/compute-node.md)
  - [네트워크 노드](docs/administrator/host-machine/network-node/network-node.md)
  - [노드 접속 계정과 SSH 포트](docs/administrator/host-machine/node-access/node-access.md)
- **네트워크**
  - [외부 IP 풀](docs/administrator/network/external-ip-pool/external-ip-pool.md)
  - [방화벽](docs/administrator/network/firewall/firewall.md)
  - [보안그룹 템플릿](docs/administrator/network/security-group-template/security-group-template.md)
  - [호스트 망](docs/administrator/network/provider-network/provider-network.md)
- **스토리지**
  - [스토리지 도메인](docs/administrator/storage/storage-domain/storage-domain.md)
  - [공용 이미지](docs/administrator/storage/public-image/public-image.md)
  - [공용 ISO](docs/administrator/storage/iso/iso.md)
  - [백업 서버](docs/administrator/storage/backup-server/backup-server.md)
  - [LUN](docs/administrator/storage/lun/lun.md)
- **저장소**
  - [쿠버네티스 레지스트리](docs/administrator/repository/registry/registry.md)
  - [패키지 저장소](docs/administrator/repository/package/package.md)
- **프로젝트**
  - [프로젝트 관리](docs/administrator/project/project-management/project-management.md)
- **접근관리**
  - [내 정보](docs/project/my-info/my-info.md)
  - [멤버](docs/administrator/access-management/member/member.md)
  - [역할](docs/administrator/access-management/role/role.md)
  - [관리자 역할](docs/administrator/access-management/admin-role/admin-role.md)
  - [권한](docs/administrator/access-management/permission/permission.md)
  - [세션](docs/administrator/access-management/session/session.md)
- **모니터링**
  - [이벤트](docs/administrator/monitoring/event/event.md)
  - [감사 로그](docs/administrator/monitoring/audit-log/audit-log.md)
  - [이벤트 트리거](docs/administrator/monitoring/event-trigger/event-trigger.md)
  - [상태 점검](docs/administrator/monitoring/status-check/status-check.md)
  - [로그 전송](docs/administrator/monitoring/log-export/log-export.md)
- **환경설정**
  - [정책 설정](docs/administrator/setting/policy-setting/policy-setting.md)
  - [알림 설정](docs/administrator/setting/alarm-setting/alarm-setting.md)
  - [사용자 연동](docs/administrator/setting/ldap/ldap.md)
  - [SSO 연동 — Microsoft Entra](docs/administrator/setting/sso/sso.md)

---

## 프로젝트 매뉴얼
- [로그인](docs/project/login/login.md)
- [내 정보](docs/project/my-info/my-info.md)
- [프로젝트 관리](docs/project/project-management/project-management.md)
- [프로젝트 홈](docs/project/home/project-home.md)
- [네트워크 토폴로지](docs/project/home/network-topology.md)
- **가상머신**
  - [인스턴스](docs/project/vm/instance/instance.md)
  - [시작 템플릿](docs/project/vm/launch-template/launch-template.md)
  - [오토 스케일링 그룹](docs/project/vm/auto-scaling/auto-scaling.md)
  - [선호도 그룹](docs/project/vm/affinity-group/affinity-group.md)
  - [SSH 키](docs/project/vm/ssh-key/ssh-key.md)
- **네트워크**
  - [VPC](docs/project/network/vpc/vpc.md)
  - [서브넷](docs/project/network/subnet/subnet.md)
  - [외부 IP](docs/project/network/external-ip/external-ip.md)
  - [플로팅 IP](docs/project/network/floating-ip/floating-ip.md)
  - [포트 포워딩](docs/project/network/port-forwarding/port-forwarding.md)
  - [로드 밸런서](docs/project/network/load-balancer/load-balancer.md)
  - [애플리케이션 로드 밸런서](docs/project/network/l7-load-balancer/l7-load-balancer.md)
  - [타겟 그룹](docs/project/network/target-group/target-group.md)
  - [애플리케이션 타겟 그룹](docs/project/network/l7-target-group/l7-target-group.md)
  - [내부 DNS](docs/project/network/private-dns/private-dns.md)
  - [대역폭 상한](docs/project/network/bandwidth-limit/bandwidth-limit.md)
- **네트워크 보안**
  - [네트워크 ACL](docs/project/security/nacl/nacl.md)
  - [보안그룹](docs/project/security/security-group/security-group.md)
- **스토리지**
  - [이미지](docs/project/storage/image/image.md)
  - [ISO](docs/project/storage/iso/iso.md)
  - [블록](docs/project/storage/block/block.md)
  - [파일 시스템](docs/project/storage/file-system/file-system.md)
  - [오브젝트 스토리지](docs/project/storage/object-storage/object-storage.md)
- **쿠버네티스**
  - [클러스터](docs/project/kubernetes/cluster/cluster.md)
- **스케줄러**
  - [일정](docs/project/scheduler/schedule/schedule.md)
- **모니터링**
  - [이벤트](docs/project/monitoring/event/event.md)

---

## 사용자 가이드
<!--
Terraform Provider 섹션 — OpenTofu 개발 중단으로 일시 비공개(2026-08-31). 복원 시 이 주석의 시작·끝 표시만 제거.
- **Terraform Provider (한국어)**
  - [Terraform Provider 가이드 홈](docs/user-guide/terraform-provider/README.md)
  - [개념 정리 (IaC 입문)](docs/user-guide/terraform-provider/guides/concepts.md)
  - [설치하기 (로컬 빌드 + dev_overrides)](docs/user-guide/terraform-provider/guides/installation.md)
  - [인증 (Authentication)](docs/user-guide/terraform-provider/guides/authentication.md)
  - [시작하기 (Getting Started)](docs/user-guide/terraform-provider/guides/getting-started.md)
  - [Singular vs Plural 데이터소스](docs/user-guide/terraform-provider/guides/data-sources.md)
  - [문제 해결 (Troubleshooting)](docs/user-guide/terraform-provider/guides/troubleshooting.md)
  - [리소스/데이터소스 카탈로그](docs/user-guide/terraform-provider/resources/README.md) — 프로젝트 / 네트워크 / 컴퓨트 / 스토리지
-->

- **빠른 시작 가이드**
  - [빠른 시작 가이드 홈](docs/user-guide/quickstarts/README.md)
  - [Cloud:iA 계정 생성하기](docs/user-guide/quickstarts/01-create-account.md)
  - [프로젝트 생성하기](docs/user-guide/quickstarts/02-create-project.md)
  - [가상 네트워크 생성과 Linux 인스턴스 생성하기](docs/user-guide/quickstarts/03-create-network-and-linux-instance.md)
  - [플로팅 IP로 인스턴스 접속하기](docs/user-guide/quickstarts/04-access-instance-via-floating-ip.md)
  - [블록 생성과 인스턴스 연결하기](docs/user-guide/quickstarts/05-create-block-and-add-to-new-instance.md)
  - [쿠버네티스 클러스터 구성하기](docs/user-guide/quickstarts/06-configure-kubernetes-cluster.md)

- **예제 및 실습 가이드**
  - [예제 및 실습 가이드 홈](docs/user-guide/examples-and-labs/README.md)
  - [역할 만들기 및 권한 부여](docs/user-guide/examples-and-labs/01-create-role-and-assign-permissions.md)
  - [알림 설정 및 이벤트 트리거](docs/user-guide/examples-and-labs/02-configure-alert-and-event-trigger.md)
  - [인스턴스 마이그레이션하기 (호스트 마이그레이션)](docs/user-guide/examples-and-labs/03-migrate-instance-cold-and-live.md)
  - [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기](docs/user-guide/examples-and-labs/04-create-windows-instance-from-iso-and-open-console.md)
  - [시작 템플릿으로 인스턴스 빠르게 만들기](docs/user-guide/examples-and-labs/05-provision-instance-from-launch-template.md)
  - [선호도 그룹으로 가상머신 나눠 배치하기](docs/user-guide/examples-and-labs/06-place-instances-with-affinity-group.md)
  - [SSH 키를 사용한 인스턴스 접속하기](docs/user-guide/examples-and-labs/07-access-instance-with-ssh-key.md)
  - [오토 스케일링 그룹으로 인스턴스 개수 관리하기](docs/user-guide/examples-and-labs/08-manage-instances-with-auto-scaling-group.md)
  - [로드 밸런서를 활용한 트래픽 분산](docs/user-guide/examples-and-labs/09-distribute-traffic-with-load-balancer.md)
  - [포트 포워딩으로 인스턴스 연결하기](docs/user-guide/examples-and-labs/10-connect-instance-via-port-forwarding.md)
  - [내부 DNS 활용하기](docs/user-guide/examples-and-labs/11-use-private-dns-and-verify-with-dig.md)
  - [네트워크 ACL 커스터마이징하기](docs/user-guide/examples-and-labs/12-customize-nacl-and-bind-subnet.md)
  - [보안그룹을 통한 인스턴스 통신 정책 만들기](docs/user-guide/examples-and-labs/13-create-security-group-traffic-policy.md)
  - [스케줄러로 인스턴스 스냅샷 주기적으로 만들기](docs/user-guide/examples-and-labs/14-schedule-recurring-instance-snapshots.md)
  - [인스턴스 스냅샷 롤백하기](docs/user-guide/examples-and-labs/15-rollback-instance-to-snapshot.md)
  - [준비한 인스턴스를 이미지로 만들어 새 인스턴스 실행하기](docs/user-guide/examples-and-labs/16-create-golden-image-from-snapshot.md)
  - [파일 시스템으로 인스턴스 간 공유 볼륨 구성](docs/user-guide/examples-and-labs/17-share-volumes-between-instances-with-nfs.md)
  - [쿠버네티스 스토리지 클래스 추가 및 PVC 생성](docs/user-guide/examples-and-labs/18-add-kubernetes-storage-class-and-pvc.md)
  - [ISO로 설치한 Windows 인스턴스를 이미지로 만들기 전 준비하기](docs/user-guide/examples-and-labs/19-prepare-windows-instance-for-golden-image.md)
  - [Rocky Linux ISO 업로드 후 VM 설치](docs/user-guide/examples-and-labs/20-install-rocky-instance-from-iso.md)
  - [호스트 헤더와 경로 조건으로 L7 요청 라우팅하기](docs/user-guide/examples-and-labs/21-route-l7-requests-by-host-and-path.md)
  - [Windows 인스턴스 추가 블록 디스크 사용하기 (diskpart)](docs/user-guide/examples-and-labs/22-use-windows-additional-block-with-diskpart.md)
  - [인스턴스 부팅 디스크 증설하기](docs/user-guide/examples-and-labs/23-grow-boot-disk.md)
  - [콘솔로 부팅 문제 진단하기](docs/user-guide/examples-and-labs/24-troubleshoot-boot-with-console.md)
  - [ISO로 설치한 Rocky 인스턴스를 이미지로 만들기 전 준비하기](docs/user-guide/examples-and-labs/25-prepare-rocky-instance-for-golden-image.md)
  - [원격 데스크톱(RDP)으로 Windows 인스턴스 접속하기](docs/user-guide/examples-and-labs/26-access-windows-instance-with-rdp.md)
  - [Windows 인스턴스의 Administrator 계정 이름 바꾸기](docs/user-guide/examples-and-labs/27-rename-windows-administrator-account.md)
  - [ISO 파일로 이미지 만들기](docs/user-guide/examples-and-labs/28-create-image-from-iso.md)
  - [qcow2 파일로 이미지와 시작 템플릿을 만들어 인스턴스 배포하기](docs/user-guide/examples-and-labs/29-deploy-instances-from-qcow2-image-and-launch-template.md)
