---
title: '라즈베리파이 5 홈서버 구축기 (3): Samba로 초간단 개인용 NAS 구축 및 PC/맥 연결하기'
description: '라즈베리파이 5에 Docker 기반 Samba(SMB) 서버를 올려 내장 스토리지와 외장 USB 드라이브를 공유하고, Windows·macOS·Linux에서 네트워크 드라이브로 연결하는 방법을 정리합니다.'
pubDate: '2026-12-12'
category: 'Tech'
tags: ['라즈베리파이5', '홈서버', 'NAS', 'Samba', 'SMB', 'Docker']
---

지난 [1편](/blog/2026-12-10-rpi5-homelab-01-docker-dockge/)과 [2편](/blog/2026-12-12-rpi5-homelab-02-adguard-home/)에서 홈서버 관리 기반(Dockge)과 DNS 광고 차단(AdGuard Home)을 구축했습니다. 이번 3편에서는 홈서버의 핵심 활용처 중 하나인 **개인용 NAS(파일 공유 서버)**를 **Samba(SMB)**로 가볍게 구축하고, 로컬 PC나 맥에서 내 드라이브처럼 연결해 쓰는 방법을 정리합니다.

---

## 1. 왜 Samba(SMB)를 Docker로 올릴까?

리눅스 호스트에 직접 `samba` 패키지를 설치하고 `/etc/samba/smb.conf`를 수정하는 방식도 있지만, Docker 컨테이너(`dperson/samba`)를 사용하면 장점이 분명합니다.

- **설정 단순화**: 복잡한 `smb.conf`를 직접 편집할 필요 없이 `compose.yaml`의 `command` 옵션 몇 줄로 계정과 공유 폴더를 한 번에 정의할 수 있습니다.
- **이식성 및 관리**: `~/stacks/nas` 폴더 하나만 관리하면 되므로, OS를 재설치하거나 다른 기기로 옮길 때도 동일한 Compose 파일로 즉시 복구됩니다.

---

## 2. 공유할 폴더 준비하기

라즈베리파이의 내장 스토리지(SD카드 또는 NVMe SSD)와 외장 USB 드라이브를 하나의 `NAS` 공유 폴더 아래에서 깔끔하게 접근할 수 있도록 디렉터리를 준비합니다.

```bash
mkdir -p ~/nas-data/internal
```

외장 하드를 연결해 사용하는 경우 보통 `/media` 아래에 마운트되므로, 컨테이너에서 `/home/<사용자명>/nas-data/internal`과 `/media`를 각각 `/share/internal`, `/share/usb`로 연결해 주면 한 번의 네트워크 연결로 두 저장소를 모두 쓸 수 있습니다.

---

## 3. `~/stacks/nas/compose.yaml` 작성 및 실행

`~/stacks/nas` 디렉터리를 만들고 아래 내용으로 `compose.yaml`을 작성합니다. (Dockge UI의 **+ Compose**에서 작성해도 동일합니다.)

```yaml
services:
  samba:
    image: dperson/samba:latest
    container_name: nas-samba
    restart: unless-stopped
    ports:
      - 139:139
      - 445:445
    environment:
      - TZ=Asia/Seoul
    volumes:
      - /home/<사용자명>/nas-data/internal:/share/internal
      - /media:/share/usb:rslave
    command:
      - -W
      - -u
      - "<NAS_아이디>;<NAS_비밀번호>;1000;<사용자명>;1000"
      - -g
      - "force user = <사용자명>"
      - -g
      - "force group = <사용자명>"
      - -s
      - "NAS;/share;yes;no;no;<NAS_아이디>"
```

### 주요 옵션 설명
- **`-W`**: 기본 작업 그룹(Workgroup) 및 호환성 옵션을 적용합니다.
- **`-u "아이디;비밀번호;UID;그룹명;GID"`**: Samba 접속 계정을 생성합니다. 호스트 사용자(`id` 명령으로 확인, 보통 UID/GID `1000`)와 맞춰 주면 파일 권한 충돌이 생기지 않습니다.
- **`-g "force user / force group"`**: PC에서 파일을 업로드했을 때 호스트에서도 일반 사용자 권한으로 바로 읽고 쓸 수 있도록 소유자를 고정합니다.
- **`-s "NAS;/share;yes;no;no;<NAS_아이디>"`**: 공유 이름(`NAS`), 공유 경로(`/share`), 탐색 가능(`yes`), 읽기 전용 아님(`no`), 게스트 차단(`no`), 허용 사용자 지정 순서입니다.
- **`:rslave` 옵션**: 호스트의 `/media`에 새로운 USB 저장장치를 꽂았을 때 컨테이너 내부에서도 실시간으로 마운트가 인식되도록 합니다.

작성이 끝났다면 컨테이너를 실행합니다.

```bash
cd ~/stacks/nas
docker compose up -d
docker compose ps
```

---

## 4. 로컬 PC / 맥에서 NAS 연결하기

이제 같은 공유기에 연결된 PC에서 라즈베리파이 NAS에 접속해 봅시다.

### Windows (네트워크 드라이브 연결)
1. **일회성 접속**: `Win + R`을 누른 뒤 `\\<라즈베리파이_IP>\NAS`를 입력하고 Enter를 누릅니다.
2. **네트워크 드라이브로 고정 연결 (추천)**:
   - **파일 탐색기** → 왼쪽 **내 PC** 우클릭 → **네트워크 드라이브 연결** 클릭.
   - 드라이브 문자(예: `Z:`)를 선택하고 폴더에 `\\<라즈베리파이_IP>\NAS` 입력.
   - **다른 자격 증명을 사용하여 연결** 및 **로그인할 때 다시 연결** 체크 후 **마침**.
   - 설정한 `<NAS_아이디>`와 `<NAS_비밀번호>`를 입력하고 **내 자격 증명 기억**을 체크합니다.

### macOS (Finder 연결)
1. **Finder** 실행 → 상단 메뉴 **이동** → **서버에 연결** (`Cmd + K`).
2. 서버 주소에 `smb://<라즈베리파이_IP>/NAS` 입력 후 **연결**.
3. **등록된 사용자**를 선택하고 `<NAS_아이디>` / `<NAS_비밀번호>` 입력.

### Linux (터미널 마운트)
파일 관리자 주소창에 `smb://<라즈베리파이_IP>/NAS`를 입력하거나, 터미널에서 CIFS로 직접 마운트할 수 있습니다.

```bash
sudo mkdir -p /mnt/rpi-nas
sudo mount -t cifs //<라즈베리파이_IP>/NAS /mnt/rpi-nas -o username=<NAS_아이디>,password='<NAS_비밀번호>'
```

---

## 5. 사용 시 팁

- **라즈베리파이 IP 고정**: 공유기 DHCP 설정에서 라즈베리파이의 MAC 주소에 내부 IP를 고정(예약)해 두면, 재부팅 후 IP가 바뀌어 네트워크 드라이브 연결이 끊기는 일을 방지할 수 있습니다.
- **외부 접속이 필요하다면**: 공유기에서 445번 포트를 직접 포트포워딩하는 것은 보안상 위험하므로, **Tailscale**이나 **WireGuard** 같은 VPN을 통해 내부망으로 접속한 뒤 동일한 IP로 접근하는 방식을 권장합니다.

---

## 마무리

이제 라즈베리파이 5가 단순한 미니 PC를 넘어 **컨테이너 관리(Dockge) + 네트워크 광고 차단(AdGuard Home) + 개인용 파일 서버(Samba NAS)** 역할을 모두 수행하게 되었습니다. 다음 편에서는 이 NAS 저장소를 활용해 **미디어 다운로드 및 스트리밍(Jellyfin, MeTube)**이나 **폴더 자동 동기화(Syncthing)**를 연동하는 방법을 다뤄보겠습니다.
