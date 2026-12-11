---
title: '라즈베리파이 5 홈서버 구축기 (2): AdGuard Home으로 집 전체 광고·트래커 DNS 차단하기'
description: '라즈베리파이 5의 Docker 환경 위에 AdGuard Home을 설치해 PC, 스마트폰, 스마트TV 등 집 안 모든 기기의 광고와 트래커를 DNS 단계에서 한 번에 차단하는 방법을 정리합니다.'
pubDate: '2026-12-12'
category: 'Tech'
tags: ['라즈베리파이5', '홈서버', 'AdGuardHome', 'DNS', '광고차단', 'Docker']
---

지난 [1편](/blog/2026-12-10-rpi5-homelab-01-docker-dockge/)에서 Docker와 Dockge를 설치해 홈서버의 관리 기반을 마련했습니다. 이번 2편에서는 홈서버를 구축하면 가장 먼저 올리게 되는 필수 서비스 중 하나인 **AdGuard Home**을 설치해 보겠습니다.

각 기기마다 브라우저 확장 프로그램을 설치하지 않아도, **공유기의 DNS 서버를 라즈베리파이로 지정**하기만 하면 집 안의 PC, 스마트폰, 태블릿, 스마트 TV까지 네트워크 전체에서 광고와 추적(트래커) 도메인을 차단할 수 있습니다.

---

## 1. AdGuard Home이란?

**AdGuard Home**은 네트워크 전체에 적용되는 오픈소스 DNS 싱크홀(Sinkhole) 서버입니다.

- **DNS 단계 차단**: 기기가 `ads.example.com` 같은 광고·트래커 도메인에 접속하려 할 때, AdGuard Home이 DNS 질의 단계에서 이를 차단(`0.0.0.0`)해 아예 광고 요청이 나가지 않도록 막습니다.
- **기기별 설치 불필요**: 앱 내 광고나 스마트 TV처럼 확장 프로그램을 깔기 어려운 기기에도 동일하게 적용됩니다.
- **직관적인 대시보드**: 어떤 기기에서 어떤 도메인으로 요청을 보내는지 실시간 쿼리 로그와 통계를 한눈에 확인할 수 있습니다.

---

## 2. 사전 확인: 호스트 53번 포트 충돌 점검

AdGuard Home은 DNS 표준 포트인 **53번(UDP/TCP)**을 사용합니다. Ubuntu나 일부 Debian 기반 리눅스에서는 `systemd-resolved`가 53번 포트를 미리 점유하고 있는 경우가 있으므로, 설치 전에 확인이 필요합니다.

```bash
sudo ss -tulpn | grep :53
```

아무것도 출력되지 않는다면(Raspberry Pi OS Lite 기본 상태) 바로 진행하면 됩니다. 만약 `systemd-resolved`가 53번 포트를 점유하고 있다면 `/etc/systemd/resolved.conf`에서 `DNSStubListener=no`로 비활성화한 뒤 재시작해 주어야 합니다.

---

## 3. Dockge에서 AdGuard Home 스택 배포하기

1편에서 만든 `~/stacks` 구조에 맞춰 `adguard-home` 스택을 생성합니다. 터미널에서 `~/stacks/adguard-home/compose.yaml` 파일을 만들거나, Dockge 웹 UI의 **+ Compose** 버튼을 눌러 아래 내용을 입력합니다.

```yaml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    environment:
      - TZ=Asia/Seoul
```

### 설정 포인트
- **`network_mode: host`**: 각 기기의 실제 로컬 IP를 AdGuard Home 대시보드에서 정확히 식별하고, DHCP/DNS 포트를 깔끔하게 바인딩하기 위해 `host` 네트워크 모드를 사용합니다.
- **볼륨 매핑**: `./work`에는 쿼리 로그와 필터 데이터가, `./conf`에는 `AdGuardHome.yaml` 설정 파일이 저장되므로 컨테이너를 업데이트해도 설정이 유지됩니다.

작성 후 컨테이너를 실행합니다.

```bash
mkdir -p ~/stacks/adguard-home/{work,conf}
cd ~/stacks/adguard-home
docker compose up -d
```

---

## 4. 초기 설정 마법사 진행하기

컨테이너가 올라간 직후에는 **3000번 포트**로 초기 설정 페이지가 열립니다. 브라우저에서 아래 주소로 접속합니다.

```text
http://<라즈베리파이_IP>:3000
```

1. **관리자 웹 인터페이스**: 접속 포트를 `80` 또는 충돌하지 않는 포트(예: `3000` 또는 `8080` 등)로 지정합니다. 라즈베리파이에서 다른 웹 서버를 함께 쓸 예정이라면 `3000`이나 별도 포트로 두는 것이 안전합니다.
2. **DNS 서버**: 수신 대기 인터페이스는 `모든 인터페이스`, 포트는 `53` 그대로 둡니다.
3. **관리자 계정 생성**: 로그인에 사용할 아이디와 비밀번호를 설정하고 마법사를 완료합니다.

설정이 끝나면 지정한 관리자 포트(예: `http://<라즈베리파이_IP>:3000`)로 로그인해 대시보드에 들어갈 수 있습니다.

---

## 5. 추천 필터 및 업스트림 DNS 설정

대시보드에 접속했다면 기본적인 차단 성능을 높이기 위해 두 가지를 설정해 두는 것이 좋습니다.

### 1) 업스트림 DNS 설정 (`설정` → `DNS 설정`)
라즈베리파이가 외부 도메인을 조회할 때 사용할 상위 DNS를 지정합니다. DoH(DNS-over-HTTPS)를 사용하면 ISP의 DNS 감청을 방지할 수 있습니다.

```text
https://dns.cloudflare.com/dns-query
https://dns.google/dns-query
```

### 2) 한국어 광고 차단 필터 추가 (`필터` → `DNS 차단 목록`)
기본 내장된 `AdGuard DNS filter` 외에 **목록 추가**를 눌러 한국어 사이트 광고에 특화된 필터를 추가하면 효과가 훨씬 좋아집니다.
- **List-KR** 또는 **YousList** 등 신뢰할 수 있는 한국어 DNS 차단 목록을 선택해 활성화합니다.

---

## 6. 공유기(또는 기기)에 DNS 적용하기

이제 집 안의 기기들이 라즈베리파이를 DNS로 쓰도록 연결할 차례입니다.

1. 공유기 관리자 페이지(예: ipTIME, ASUS 등)에 접속합니다.
2. **내부 네트워크(LAN) 설정 / DHCP 서버 설정** 메뉴로 이동합니다.
3. **기본 DNS 서버**에 `<라즈베리파이_IP>`를 입력하고 저장합니다. (보조 DNS는 비워 두거나, 라즈베리파이 점검 시 인터넷 끊김을 막고 싶다면 `1.1.1.1` 등을 보조로 둘 수 있습니다. 단, 보조 DNS를 두면 일부 광고가 보조 DNS를 통해 우회될 수 있습니다.)
4. 공유기 설정 적용 후 PC나 스마트폰의 Wi-Fi를 껐다 켜서 새 DNS 정보를 받아옵니다.

이제 AdGuard Home 대시보드의 **쿼리 로그**에 집 안 기기들의 DNS 요청과 차단 내역이 실시간으로 올라오는 것을 확인할 수 있습니다.

---

## 다음 편 예고

네트워크의 광고 차단 관문을 세웠으니, 다음 3편에서는 라즈베리파이에 **Samba 기반 개인용 NAS**를 구축하고 Windows·macOS·Linux PC에서 네트워크 드라이브로 연결해 파일을 주고받는 방법을 알아보겠습니다.
