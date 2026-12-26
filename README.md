# Docker 호스트 준비

기존 Docker 데몬을 시작하고 지정한 계정을 docker 그룹에 추가합니다. 필요하면 서비스가 공유할 브리지 네트워크를 만듭니다.

Docker Engine과 관리자 계정을 먼저 준비하세요. 이 role은 소켓 파일을 직접 생성하거나 권한을 바꾸지 않습니다.

[전체 Ansible Role 목록과 사용 가이드](https://github.com/codesuiteapp/ansible-roles/blob/main/docs/roles.md)

## 사용 가이드

1. [설치와 첫 실행](docs/getting-started.md)
2. [주요 설정과 기본값](docs/configuration.md)
3. [업그레이드와 복구](docs/upgrade.md)
4. [문제 해결](docs/troubleshooting.md)

[기본값](defaults/main.yml) · [실행 작업](tasks/main.yml) · [이슈](https://github.com/codesuiteapp/ansible-role-docker/issues) · [라이선스](LICENSE)
