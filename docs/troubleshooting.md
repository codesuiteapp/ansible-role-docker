# Docker 호스트 준비 문제 해결

## 서비스가 없음

`docker.service`와 Engine 설치 상태를 확인합니다. 패키지 목록만으로 Engine 설치가 보장되지 않습니다.

## 계정 조회 실패

User role로 계정을 먼저 만들고 `getent passwd appadm`으로 확인합니다.

## 네트워크 생성 실패

데몬 접근 권한과 대상 Python의 requests 설치를 확인하고 `dkr_network`를 소비 서비스와 맞춥니다.

[README로 돌아가기](../README.md)
