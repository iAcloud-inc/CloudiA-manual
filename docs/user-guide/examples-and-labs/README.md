# 예제 및 실습 가이드

이 섹션은 Cloud:iA 기능을 실제 운영 시나리오 중심으로 따라 할 수 있는 실습 가이드를 제공합니다.

### 관리자
- [역할 만들기 및 권한 부여](./01-create-role-and-assign-permissions.md)
- [알림 설정 및 이벤트 트리거](./02-configure-alert-and-event-trigger.md)
- [인스턴스 마이그레이션하기 (호스트 마이그레이션)](./03-migrate-instance-cold-and-live.md)
- [Veeam 백업 디스크를 이미지로 반입해 서버를 인스턴스로 옮기기](./31-import-veeam-backup-disk-as-image-and-move-server.md)

---

### 프로젝트
- [ISO로 Windows 인스턴스 만들고 콘솔로 확인하기](./04-create-windows-instance-from-iso-and-open-console.md)
- [시작 템플릿으로 인스턴스 빠르게 만들기](./05-provision-instance-from-launch-template.md)
- [선호도 그룹으로 가상머신 나눠 배치하기](./06-place-instances-with-affinity-group.md)
- [SSH 키를 사용한 인스턴스 접속하기](./07-access-instance-with-ssh-key.md)
- [오토 스케일링 그룹으로 인스턴스 개수 관리하기](./08-manage-instances-with-auto-scaling-group.md)
- [로드 밸런서를 활용한 트래픽 분산](./09-distribute-traffic-with-load-balancer.md)
- [포트 포워딩으로 인스턴스 연결하기](./10-connect-instance-via-port-forwarding.md)
- [내부 DNS 활용하기](./11-use-private-dns-and-verify-with-dig.md)
- [네트워크 ACL 커스터마이징하기](./12-customize-nacl-and-bind-subnet.md)
- [보안그룹을 통한 인스턴스 통신 정책 만들기](./13-create-security-group-traffic-policy.md)
- [스케줄러로 인스턴스 스냅샷 주기적으로 만들기](./14-schedule-recurring-instance-snapshots.md)
- [인스턴스 스냅샷 롤백하기](./15-rollback-instance-to-snapshot.md)
- [준비한 인스턴스를 이미지로 만들어 새 인스턴스 실행하기](./16-create-golden-image-from-snapshot.md)
- [파일 시스템으로 인스턴스 간 공유 볼륨 구성](./17-share-volumes-between-instances-with-nfs.md)
- [쿠버네티스 스토리지 클래스 추가 및 PVC 생성](./18-add-kubernetes-storage-class-and-pvc.md)
- [ISO로 설치한 Windows 인스턴스를 이미지로 만들기 전 준비하기](./19-prepare-windows-instance-for-golden-image.md)
- [Rocky Linux ISO 업로드 후 VM 설치](./20-install-rocky-instance-from-iso.md)
- [호스트 헤더와 경로 조건으로 L7 요청 라우팅하기](./21-route-l7-requests-by-host-and-path.md)
- [Windows 인스턴스 추가 블록 디스크 사용하기 (diskpart)](./22-use-windows-additional-block-with-diskpart.md)
- [인스턴스 부팅 디스크 증설하기](./23-grow-boot-disk.md)
- [콘솔로 부팅 문제 진단하기](./24-troubleshoot-boot-with-console.md)
- [ISO로 설치한 Rocky 인스턴스를 이미지로 만들기 전 준비하기](./25-prepare-rocky-instance-for-golden-image.md)
- [원격 데스크톱(RDP)으로 Windows 인스턴스 접속하기](./26-access-windows-instance-with-rdp.md)
- [Windows 인스턴스의 Administrator 계정 이름 바꾸기](./27-rename-windows-administrator-account.md)
- [ISO 파일로 이미지 만들기](./28-create-image-from-iso.md)
- [qcow2 파일로 이미지와 시작 템플릿을 만들어 인스턴스 배포하기](./29-deploy-instances-from-qcow2-image-and-launch-template.md)
- [Veeam 백업 서버로 인스턴스 백업하기](./30-back-up-instance-with-veeam-backup-server.md)
- [Veeam 복구 미디어로 서버를 인스턴스에 복원하기](./32-restore-server-to-instance-with-veeam-recovery-media.md)
- [Windows 인스턴스 안에서 설정 바꾸기](./33-change-windows-settings-in-guest.md)
