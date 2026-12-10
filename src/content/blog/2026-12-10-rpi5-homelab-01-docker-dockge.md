---
title: '라즈베리파이 5 홈서버 구축기 (1): Docker와 Dockge로 컨테이너 관리 UI 한 번에 세팅하기'
description: '라즈베리파이 5(ARM64)에 Docker와 Docker Compose를 설치하고, 직관적인 웹 관리 UI인 Dockge를 구축해 ~/stacks 구조로 홈서버 서비스를 깔끔하게 관리하는 방법을 정리합니다.'
pubDate: '2026-12-10'
category: 'Tech'
tags: ['라즈베리파이5', '홈서버', 'Docker', 'Dockge', 'ARM64', '리눅스']
---

저전력·무소음(또는 저소음)으로 24시간 켜둘 수 있는 **라즈베리파이 5**는 개인 홈서버 입문용으로 가장 인기가 높은 기기입니다. 하지만 서비스가 하나둘 늘어나다 보면 매번 SSH로 접속해 `docker compose up -d`, `docker compose logs`를 치는 일이 꽤 번거로워집니다.

이번 **라즈베리파이 5 홈서버 구축 시리즈**의 첫 번째 글에서는 홈서버의 뼈대가 되는 **Docker 환경 구성**과 `docker-compose.yml` 파일을 웹에서 바로 편집·배포할 수 있는 경량 관리 도구 **Dockge** 설치 방법을 정리합니다.

---

## 1. 왜 Portainer 대신 Dockge를 선택했을까?

컨테이너 관리 웹 UI로는 Portainer가 가장 유명하지만, 개인 홈서버에서는 **Dockge**가 훨씬 가볍고 직관적인 경우가 많습니다.

- **Compose 파일 중심 관리**: 서버의 특정 폴더(`~/stacks/<서비스명>/docker-compose.yml`)를 그대로 읽어와 UI에 보여줍니다. UI에서 수정해도 실제 파일이 그대로 갱신되고, 반대로 터미널에서 수정해도 UI에 즉시 반영됩니다.
- **가벼운 리소스 사용**: 라즈베리파이 같은 ARM64 환경에서도 메모리 점유율이 매우 낮습니다.
- **실시간 로그 & 터미널**: 웹 화면에서 컨테이너 로그 스트리밍, 업데이트(`pull` 후 재시작), 간단한 컨테이너 내부 셸 접속까지 한 번에 가능합니다.

---

## 2. 라즈베리파이 5에 Docker 설치하기

Raspberry Pi OS Lite (64-bit, Debian 기반) 환경에서 공식 스크립트를 이용해 Docker Engine과 Compose 플러그인을 설치합니다.

```bash
# 패키지 목록 업데이트 및 필수 도구 설치
sudo apt update && sudo apt upgrade -y

# Docker 공식 설치 스크립트 실행
curl -fsSL https://get.docker.com | sh

# 현재 사용자에게 docker 실행 권한 부여 (sudo 없이 실행)
sudo usermod -aG docker $USER
```

권한을 반영하려면 로그아웃 후 다시 SSH로 접속하거나 아래 명령으로 세션을 갱신합니다.

```bash
newgrp docker
docker --version
docker compose version
```

`Docker version ...`과 `Docker Compose version v2...`가 정상 출력되면 준비 완료입니다.

---

## 3. 스택 디렉터리(`~/stacks`) 구조 잡기

앞으로 추가할 모든 서비스(AdGuard Home, NAS, Syncthing, 미디어 서버 등)를 한곳에서 체계적으로 관리할 수 있도록 디렉터리 구조를 미리 통일해 둡니다.

```bash
mkdir -p ~/stacks/dockge/data
cd ~/stacks/dockge
```

이렇게 서비스별로 폴더를 분리해 두면:
1. 백업할 때 `~/stacks` 폴더만 통째로 복사하면 설정(`docker-compose.yml`)과 볼륨 데이터를 함께 보존할 수 있고,
2. Dockge가 `/stacks` 경로를 스캔해 모든 서비스를 자동으로 인식합니다.

---

## 4. Dockge `docker-compose.yml` 작성 및 실행

`~/stacks/dockge/docker-compose.yml` 파일을 작성합니다.

```yaml
services:
  dockge:
    image: louislam/dockge:latest
    restart: unless-stopped
    ports:
      - 5001:5001
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/data
      - /home/<사용자명>/stacks:/stacks
    environment:
      - DOCKGE_STACKS_DIR=/stacks
```

> **주의:** `/home/<사용자명>/stacks:/stacks` 부분은 본인의 실제 홈 디렉터리 경로(예: `/home/pi/stacks`)로 맞춰 주세요. `DOCKGE_STACKS_DIR` 값과 컨테이너 내부 마운트 경로(`/stacks`)가 일치해야 합니다.

작성이 끝났다면 컨테이너를 백그라운드로 실행합니다.

```bash
docker compose up -d
```

실행 상태를 확인합니다.

```bash
docker compose ps
```

---

## 5. 웹 UI 접속 및 초기 계정 생성

같은 공유기 네트워크에 연결된 PC나 스마트폰 브라우저에서 아래 주소로 접속합니다.

```text
http://<라즈베리파이_IP>:5001
```

첫 접속 시 관리자 아이디와 비밀번호를 생성하는 화면이 나타납니다. 계정을 생성하고 로그인하면 왼쪽 사이드바에 `dockge` 스택이 이미 등록되어 있는 것을 확인할 수 있습니다.

앞으로 새로운 서비스를 추가할 때는 상단의 **+ Compose** 버튼을 눌러 스택 이름과 YAML 내용을 입력하기만 하면, `~/stacks/<스택이름>/docker-compose.yml` 파일이 자동 생성되면서 바로 컨테이너가 올라갑니다.

---

## 다음 편 예고

홈서버의 관리 기반을 마련했으니, 다음 편에서는 이 위에 **AdGuard Home**을 올려 **집 전체 인터넷의 광고와 트래커를 DNS 단계에서 차단**하는 방법을 다뤄보겠습니다.
