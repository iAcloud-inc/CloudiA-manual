# 문제 해결

| 증상 | 원인 | 조치 |
|---|---|---|
| `no CloudiA endpoint configured` (종료 코드 2) | 접속할 주소가 없음 | `cloudiactl login --endpoint https://<웹 콘솔 주소>` 로 처음 로그인하거나 `cloudiactl config set endpoint <주소>` |
| `plain http:// is allowed only for loopback` | `http://` 주소 | 웹 콘솔의 `https://` 주소를 씁니다 |
| 인증서 오류(`x509: certificate signed by unknown authority`) | 사설 인증서를 쓰는 설치 | 관리자에게 CA 인증서를 받아 `--ca-bundle <파일>` 또는 `cloudiactl config set ca-bundle <파일>`. 시험 환경에서만 `--insecure` |
| 종료 코드 3, `REAUTH_REQUIRED` | 로그인 만료, 비밀번호 변경, 계정 비활성화 | `cloudiactl login` 으로 다시 로그인 |
| 승인 화면에서 **허용**이 눌리지 않음 | 코드 확인란 미선택, 비밀번호 또는 일회용 코드 칸이 비어 있음 | 터미널 코드와 같은지 확인하고 확인란을 선택, 빈 칸을 채움 |
| 승인 화면이 "요청이 만료되었습니다" | 10분이 지남 | 터미널에서 `cloudiactl login` 을 다시 실행 |
| 승인 화면이 "비밀번호나 일회용 코드를 세 번 틀려 요청을 취소했습니다" | 비밀번호나 일회용 코드를 세 번 틀림 | 터미널에서 다시 로그인을 시작 |
| `no project with name …` 또는 `no project with id …` (종료 코드 5) | 프로젝트 이름·ID 가 틀렸거나 이 계정이 구성원이 아님 | `cloudiactl project list` 로 쓸 수 있는 프로젝트를 확인합니다 |
| `no project selected` (종료 코드 2) | 프로젝트를 지정하지 않음 | `--project`, `CLOUDIA_PROJECT`, `cloudiactl config set project <이름>` 중 하나로 지정합니다 |
| `the list changed after it was read; nothing was sent` (종료 코드 10) | 목록을 통째로 바꾸는 명령을 실행하는 사이 다른 사람이 같은 목록을 바꿈 | 목록을 다시 보고, 하려던 변경이 여전히 맞으면 같은 명령을 다시 실행합니다([기본 사용법](./usage.md)의 "목록을 통째로 바꾸는 동작") |
| `the file system changed after it was read (…); nothing was sent` (종료 코드 10) | `file-system resize`·`reconfigure` 를 실행하는 사이 파일 시스템의 이름이나 크기가 바뀜 | `cloudiactl file-system get` 으로 다시 확인하고 같은 명령을 다시 실행합니다 |
| 종료 코드 4 (권한 없음) | 그 작업 권한이 없거나 프로젝트 구성원이 아님 | 오류의 `requiredPermissions` 를 관리자에게 전달 |
| `CLOUDIA_AUTH_CLIENT_ID must not be cloudia-secure-login` | 웹 콘솔 로그인용 클라이언트를 환경 변수에 넣음 | `CLOUDIA_AUTH_*` 환경 변수를 지우고 `cloudiactl login` 을 씁니다 |
| `the keychain is not available` 경고 | 키 저장소를 쓸 수 없는 환경 | 로그인 정보가 소유자 전용 파일에 저장됩니다. 그 기기를 다른 사람과 같이 쓰지 마세요 |
| macOS 에서 실행이 막힘 | 브라우저로 받은 파일의 격리 표시 | [설치하기](./install.md)의 `xattr` 명령 |
| Windows 에서 설치 명령이 `cannot download …` 로 실패하고 `does not support TLS 1.3` 안내가 붙음 | Windows 10·Windows Server 2019 이하는 TLS 1.3 을 지원하지 않음 | [설치하기](./install.md)의 "파일로 받기"로 브라우저에서 받아 설치. 브라우저가 Internet Explorer 11 뿐이면(Windows Server 2016·2019 등) 웹 콘솔을 열지 못하므로 Edge·Chrome 이 있는 다른 PC 에서 받아 옮김 |
| Windows 설치 명령이 `the certificate of … is not trusted` | 웹 콘솔 인증서가 받은 CA 로 발급되지 않았거나, 접속 주소가 인증서와 다르거나, 유효기간이 지남 | 창을 연 주소와 같은 주소인지 확인한다. 같으면 설치하지 말고 관리자에게 알린다 |
| `curl … install.sh` 가 `SSL certificate problem` | 지문이 없는 옛 명령을 썼다 | **CLI 다운로드** 창에서 명령을 다시 복사해 실행([설치하기](./install.md)) |
| `cannot read …/ca.crt (curl and openssl are required)` | `openssl` 이 없거나 웹 콘솔에 닿지 않는다 | `openssl` 을 설치하거나 웹 콘솔 주소에 접속되는지 확인 |
| `CA certificate fingerprint does not match` | 받은 CA 인증서가 창이 본 것과 다르다(중간에서 바뀌었거나 다른 서버) | 설치하지 말고 관리자에게 알린다 |
| `cloudiactl update` 가 `cannot write to …` | 설치된 파일의 폴더에 쓸 권한이 없음 | `cloudiactl install` 로 사용자 폴더에 다시 설치하고 그 파일을 씁니다 |
| `cloudiactl update` 가 `does not serve cloudiactl downloads` | 이 Cloud:iA 에 CLI 다운로드가 없음 | 관리자에게 문의합니다 |
| `cloudiactl update` 가 `refusing to update: TLS certificate verification is disabled` | `--insecure`, `CLOUDIA_TLS_INSECURE` 또는 프로필 `tls-insecure` 로 인증서 검증을 끈 상태 | 관리자에게 CA 인증서를 받아 `--ca-bundle <파일>` 로 실행합니다. 시험 환경에서만 `--allow-insecure` 를 붙입니다 |
| `cloudiactl update` 가 `refusing to update: … serves no signature this cloudiactl trusts` | 정식 릴리스 CLI 가 서명 없는 웹 콘솔(개발 환경, 서명 도입 전 Cloud:iA)을 만남 | 그 콘솔을 믿을 수 있으면 `--allow-unsigned` 를 붙입니다. 설치 명령은 `CLOUDIA_ALLOW_UNSIGNED=1` |
| `cloudiactl update` 가 `signature verification failed for SHA256SUMS` | 웹 콘솔의 체크섬 목록이 서명과 맞지 않음(변조 가능성) | 진행하지 말고 관리자에게 알립니다. `--allow-unsigned` 로도 넘어가지 않습니다 |
| 설치 명령이 `openssl is required to verify the download signature` | PC 에 `openssl` 이 없음 | `openssl` 을 설치하고 다시 실행합니다 |

## 요청과 응답 보기

`--debug` 를 붙이면 보낸 요청과 받은 응답의 요약이 표준 오류에 나옵니다. 토큰은 나오지 않습니다. 문의할 때는 오류의 `requestId` 를 함께 알려 주세요.

```bash
cloudiactl --debug instance list
```
