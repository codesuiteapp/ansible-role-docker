# Docker 호스트 준비 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `adm_user` | appadm | 이미 존재하는 계정입니다. root이면 그룹 등록을 건너뜁니다. |
| `dkr_packages` | docker-compose, python3-pip | 대상 OS에서 제공하는 패키지로 조정합니다. pacman은 설치 작업을 건너뜁니다. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 공유 네트워크가 필요한 서비스보다 먼저 활성화합니다. |
| `var_run_dkr` | /var/run/docker.sock | 이전 설정과의 호환을 위해 남은 변수입니다. 현재 작업은 이 경로를 수정하지 않습니다. |

[기본 변수](../defaults/main.yml)

[README로 돌아가기](../README.md)
