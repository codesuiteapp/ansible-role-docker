# Docker 호스트 준비 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다.

systemd와 Docker Engine이 설치된 Debian 계열 VM에서 `appadm` 계정과 docker 그룹을 확인합니다. 대상 Python에 requests가 필요합니다. 기존 Compose v2를 유지하도록 예제에서 패키지 목록을 재정의합니다.

```bash
mkdir -p ~/role-labs/docker/roles
cd ~/role-labs/docker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-docker.git roles/codesuiteapp.docker
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-docker roles/codesuiteapp.docker`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-docker on an isolated host
  hosts: lab
  become: true
  vars:
    adm_user: appadm
    dkr_packages:
      - python3-pip
    use_dkr_net: true
    dkr_network: devops_net
  roles:
    - codesuiteapp.docker
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml --limit node1
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
systemctl is-active docker
id -nG appadm
sudo docker network inspect devops_net --format '{{.Driver}}'
```

데몬은 active, 그룹 목록에는 docker, 네트워크 드라이버에는 bridge가 표시되어야 합니다. 새 그룹 권한은 다시 로그인한 후 확인합니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 같은 입력에서 변경된 작업이 있으면 해당 경로와 이전 상태를 비교하세요.

[README로 돌아가기](../README.md)
