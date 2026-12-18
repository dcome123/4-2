# 수행 내역서 — 내 서버에 아무나 못 들어오게 문단속하기

> 실습 서버: Docker 컨테이너 `practice` (Ubuntu 22.04, x86_64) · 작업 계정: `learner`(sudo 가능, 역할 그룹 미소속)
> 모든 출력은 직접 실행해 얻은 표준 출력 원문입니다. 키 값은 기록하지 않았습니다.

## 1. 점검 표

| 항목 | 확인 명령어 | 결과 |
|------|------------|------|
| SSH 포트 설정값 | `sudo sshd -T \| grep -E "^port\|^permitrootlogin"` | ✅ `port 20022` |
| SSH 실제 리슨 | `ss -tlnH \| grep 20022` | ✅ `0.0.0.0:20022`, `[::]:20022` LISTEN |
| root 원격 로그인 차단 | `sudo sshd -T …` / `ssh -p 20022 root@localhost` | ✅ `permitrootlogin no`, `Permission denied` |
| 방화벽 활성 + 허용 포트 2개 | `sudo ufw status verbose` | ✅ `Status: active`, 20022/tcp·15034/tcp만 허용 |
| 계정 3개·그룹 2개 소속 | `id agent-admin; id agent-dev; id agent-test` | ✅ admin·dev는 common+core, test는 common만 |
| sudoers 규칙 문법 | `sudo visudo -cf /etc/sudoers.d/agent-admin` | ✅ `parsed OK` |
| `upload_files` 접근 허용 | `sudo -u agent-dev touch …` / `sudo -u agent-test ls …` | ✅ dev 쓰기 성공, test 읽기 성공 |
| 핵심 그룹 밖 계정 접근 거부 | `sudo -u agent-test ls …/api_keys`, `ls /var/log/agent-app` | ✅ `Permission denied` |
| `upload_files` ACL 설정·확인 | `sudo setfacl …` / `sudo getfacl …` | ✅ `user:agent-test:r-x`, `default:user:agent-test:r-x` |
| 키 파일·로그 디렉토리 핵심 그룹 제한 | `ls -l` / `ls -ld` | ✅ `agent-core`, `rw-rw----` / `rws---` |
| 환경 변수 4종 (새 셸) | `sudo -iu agent-admin env \| grep AGENT_` | ✅ 4종 모두 읽힘 |
| 실행 점검 5단계 + READY | 실행 파일 직접 실행 | ✅ `Agent READY`, 15034 리슨 |
| 프로세스 2개 | `ps -u agent-admin` | ✅ `agent-app-linux` 2줄 |

## 2. 작업 순서

1. 사전 확인: 컨테이너 `practice`의 포트 매핑·`NET_ADMIN` 권한, 접속 계정, 아키텍처, 패키지 설치 상태
   - ⚠️ 실패하면: `NET_ADMIN`이 없으면 방화벽 활성화가 실패하고, 포트 매핑이 없으면 호스트에서 접속할 수 없다.
2. **되돌리기 절차 기록**과 `sshd_config` 백업 (설정 변경 전)
   - ⚠️ 실패하면: 백업 없이 수정하면 잘못된 설정을 복구할 방법이 없다.
3. 방화벽 허용 규칙 2개 추가 (방화벽은 아직 꺼 둔 상태)
   - ⚠️ 실패하면: 규칙 없이 방화벽을 켜면 사용 중인 접속이 끊긴다.
4. `sshd_config` 수정(포트 20022, root 차단) → `sshd -t` → sshd 시작 → 새 접속으로 점검
   - ⚠️ 실패하면: 문법 오류가 있으면 sshd가 뜨지 않고(`sshd -t`로 예방), `/run/sshd`가 없으면 시작이 실패한다.
5. 방화벽 활성화와 허용 포트 확인
   - ⚠️ 실패하면: 허용 규칙이 빠져 있으면 20022·15034가 모두 막힌다.
6. 계정 3개·그룹 2개 생성, sudoers 규칙과 문법 검사
   - ⚠️ 실패하면: 그룹이 없으면 계정 생성이 실패하고, sudoers 문법 오류는 sudo 전체를 망가뜨린다(`visudo -cf`로 예방).
7. 디렉토리 생성과 그룹 권한, ACL 설정, 접근 허용·거부 확인
   - ⚠️ 실패하면: 홈 디렉토리 통과(x) 권한이 없으면 하위 디렉토리에 닿지 못하고, 그룹 권한만으로는 `agent-test`만 분리할 수 없다.
8. 키 파일 생성·권한 설정, 환경 변수 4종 설정
   - ⚠️ 실패하면: 권한이 너무 넓으면 키가 노출되고 너무 좁으면 점검 3단계가 실패하며, 환경 변수가 빠지면 2단계가 실패한다.
9. 실행 파일 배치 후 `agent-admin`으로 실행, 점검 5단계와 리슨·프로세스 확인
   - ⚠️ 실패하면: 멈춘 단계 번호가 다시 볼 요구사항을 알려 준다(아래 5단계 표).
10. 보너스: 방화벽 규칙·ACL 되돌리기와 재적용 (→ [bonus.md](./bonus.md))
   - ⚠️ 실패하면: 재적용을 빼먹으면 `agent-test`가 쓰기 가능한 상태로 남는다.

순서를 바꾸면 생기는 위험

- **SSH 설정 변경 전에 백업·`sshd -t`**: 문법 오류가 있는 채로 재시작하면 sshd가 뜨지 않아 접속 수단을 잃습니다.
- **방화벽은 허용 규칙을 먼저 추가한 뒤 활성화**: 기본 차단이 먼저 켜지면 새 SSH 포트(20022)와 앱 포트(15034)까지 막힙니다.
- **계정·그룹을 먼저 만든 뒤 디렉토리 소유자·그룹 지정**: 그룹이 없으면 `chown`이 실패합니다.
- **디렉토리 권한을 잡은 뒤 키 파일 생성**: 그래야 파일이 `agent-core` 그룹을 이어받습니다(setgid `2770`).
- **키 파일·환경 변수·권한을 모두 맞춘 뒤 앱 실행**: 하나라도 어긋나면 그 단계에서 점검이 멈춥니다.

## 3. 되돌리기 절차

설정을 바꾸기 **전에** 적어 둔 절차를 그대로 실었습니다.

```
[SSH 되돌리기]   sudo cp -a /etc/ssh/sshd_config.bak /etc/ssh/sshd_config → sudo sshd -t → sshd 재시작
[접속을 잃었을 때] Windows에서 docker exec -it -u root practice bash 로 진입해 위 절차 수행
[방화벽 되돌리기] sudo ufw disable (규칙 제거: sudo ufw delete allow 20022/tcp, 15034/tcp)
```

접속을 잃었을 때 복구 순서

1. Windows에서 `docker exec -it -u root practice bash`로 컨테이너에 root로 진입한다.
2. `cp -a /etc/ssh/sshd_config.bak /etc/ssh/sshd_config`로 설정을 복구한다.
3. `sshd -t`로 문법을 검사한다 (오류가 없어야 함).
4. 실행 중인 sshd를 `pkill -x sshd`로 끝내고 `/usr/sbin/sshd`로 다시 시작한다.
5. 방화벽 때문에 막혔다면 `ufw disable`로 끄거나 `ufw delete allow …`로 규칙을 정리한다.

보너스 과제 단계에서 아래 한 줄을 추가했습니다.

```
[ACL 되돌리기]   sudo setfacl -x u:agent-test,d:u:agent-test /home/agent-admin/agent-app/upload_files
```

## 4. 항목별 확인 출력

### 4-1. 사전 확인

```console
PS> docker inspect practice --format "CapAdd={{.HostConfig.CapAdd}} Ports={{.HostConfig.PortBindings}}"
CapAdd=[CAP_NET_ADMIN] Ports=map[22/tcp:[{invalid IP 20022}] 15034/tcp:[{invalid IP 15034}]]

$ id
uid=1000(learner) gid=1000(learner) groups=1000(learner),27(sudo)
$ uname -m
x86_64
$ sudo apt-get update && sudo apt-get install -y openssh-server ufw acl iproute2
...
acl is already the newest version (2.3.1-1).
iproute2 is already the newest version (5.15.0-1ubuntu2.2).
openssh-server is already the newest version (1:8.9p1-3ubuntu0.18).
ufw is already the newest version (0.36.1-4ubuntu0.1).
0 upgraded, 0 newly installed, 0 to remove and 2 not upgraded.
```

> 참고: 컨테이너 안에서 `sudo`를 쓰기 위해 `learner` 암호를 재설정해야 했습니다. (Windows에서 `docker exec -u root practice passwd learner` 사용, 암호는 기록하지 않음)

### 4-2. SSH 접속 보안

포트를 `20022`로 바꾸면 기본 포트 22를 노리는 자동 스캔을 피하고, root 원격 로그인을 막으면 공격자가 계정 이름까지 맞혀야 해 무차별 대입의 효과가 줄어듭니다. 아래에서 설정값(`sshd -T`)과 실제 리슨(`ss`)을 둘 다 확인하고, 새 접속으로 점검했습니다.

백업과 변경 전 상태

```console
$ sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
$ ls -l /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
-rw-r--r-- 1 root root 3254 Oct  8 17:31 /etc/ssh/sshd_config
-rw-r--r-- 1 root root 3254 Oct  8 17:31 /etc/ssh/sshd_config.bak
$ sudo mkdir -p /run/sshd
$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 22
permitrootlogin without-password
```

설정 변경과 문법 검사 (재시작 전)

```console
$ sudo sed -i -E 's/^#?Port .*/Port 20022/; s/^#?PermitRootLogin .*/PermitRootLogin no/' /etc/ssh/sshd_config
$ grep -nE "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
14:Port 20022
33:PermitRootLogin no
$ sudo sshd -t; echo "sshd -t exit: $?"
sshd -t exit: 0
$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
```

sshd 시작과 실제 리슨 확인

```console
$ sudo /usr/sbin/sshd
$ ss -tlnH | grep 20022
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
```

새 접속으로 점검 (사용 중인 셸은 닫지 않은 상태)

```console
$ ssh -p 20022 -o StrictHostKeyChecking=accept-new learner@localhost whoami
learner
$ ssh -p 20022 -o NumberOfPasswordPrompts=1 root@localhost
root@localhost: Permission denied (publickey,password).
```

### 4-3. 방화벽 정책

기본 정책은 `deny (incoming)`이라 허용하지 않은 포트는 모두 막히고, 허용 규칙을 먼저 추가한 뒤에 켜야 사용 중인 접속이 끊기지 않습니다. 그래서 규칙 추가 → `Status: inactive` 확인 → `ufw enable` 순서로 진행했습니다.

허용 규칙을 먼저 추가하고(방화벽 꺼진 상태), 그다음 활성화했습니다.

```console
$ sudo ufw allow 20022/tcp
$ sudo ufw allow 15034/tcp
Rules updated
Rules updated (v6)
Rules updated
Rules updated (v6)
$ sudo ufw status
Status: inactive

$ sudo ufw enable
Firewall is active and enabled on system startup
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere
15034/tcp                  ALLOW IN    Anywhere
20022/tcp (v6)             ALLOW IN    Anywhere (v6)
15034/tcp (v6)             ALLOW IN    Anywhere (v6)
```

### 4-4. 역할 계정과 그룹, sudoers

```console
$ sudo groupadd agent-common
$ sudo groupadd agent-core
$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-admin
$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-dev
$ sudo useradd -m -s /bin/bash -G agent-common agent-test
$ id agent-admin; id agent-dev; id agent-test
uid=1003(agent-admin) gid=1006(agent-admin) groups=1006(agent-admin),1004(agent-common),1005(agent-core)
uid=1004(agent-dev) gid=1007(agent-dev) groups=1007(agent-dev),1004(agent-common),1005(agent-core)
uid=1005(agent-test) gid=1008(agent-test) groups=1008(agent-test),1004(agent-common)
```

그룹 분류 기준

| 계정 | 역할 | agent-common | agent-core | `upload_files` | `api_keys`·`/var/log/agent-app` |
|------|------|:---:|:---:|----------------|--------------------------------|
| agent-admin | 관리자 | ✅ | ✅ | 읽기·쓰기 | 읽기·쓰기 |
| agent-dev | 개발자 | ✅ | ✅ | 읽기·쓰기 | 읽기·쓰기 |
| agent-test | 테스터 | ✅ | ❌ | 읽기만 (ACL) | 접근 불가 |

위 `id` 출력과 표가 대응합니다. admin·dev의 `groups=` 목록에는 `agent-common`, `agent-core`가 모두 있고, test에는 `agent-common`만 있습니다.

sudoers 규칙 한 줄과 문법 검사

```console
$ echo "agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status" | sudo tee /etc/sudoers.d/agent-admin
$ sudo chmod 440 /etc/sudoers.d/agent-admin
$ sudo visudo -cf /etc/sudoers.d/agent-admin
/etc/sudoers.d/agent-admin: parsed OK
$ sudo -u agent-admin sudo -n ufw status | head -3
Status: active

To                         Action      From
```

### 4-5. 디렉토리 권한과 ACL

```console
$ B=/home/agent-admin/agent-app
$ sudo mkdir -p $B/upload_files $B/api_keys /var/log/agent-app
$ sudo chown agent-admin:agent-common $B $B/upload_files
$ sudo chown agent-admin:agent-core $B/api_keys /var/log/agent-app
$ sudo chmod 750 $B
$ sudo chmod 2770 $B/upload_files $B/api_keys /var/log/agent-app
$ sudo chmod o+x /home/agent-admin
$ ls -ld /home/agent-admin $B $B/upload_files $B/api_keys /var/log/agent-app
ls: cannot access '/home/agent-admin/agent-app/upload_files': Permission denied
ls: cannot access '/home/agent-admin/agent-app/api_keys': Permission denied
drwxr-x--x 3 agent-admin agent-admin  4096 Dec 18 04:19 /home/agent-admin
drwxr-x--- 4 agent-admin agent-common 4096 Dec 18 04:19 /home/agent-admin/agent-app
drwxrws--- 2 agent-admin agent-core   4096 Dec 18 04:19 /var/log/agent-app
$ sudo -u agent-admin ls -ld $B/upload_files $B/api_keys
drwxrws--- 2 agent-admin agent-core   4096 Dec 18 04:19 /home/agent-admin/agent-app/api_keys
drwxrws--- 2 agent-admin agent-common 4096 Dec 18 04:19 /home/agent-admin/agent-app/upload_files
```

> `learner`는 두 그룹에 속하지 않아 `upload_files`, `api_keys`가 `Permission denied`로 보이는 것이 정상입니다.

ACL 설정과 확인 (`agent-test`만 읽기)

```console
$ U=/home/agent-admin/agent-app/upload_files
$ sudo setfacl -m u:agent-test:rx,d:u:agent-test:rx $U
$ sudo getfacl $U
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---
```

💡 `agent-test`도 `agent-common` 소속이라 그룹 권한(`rwx`)을 따르므로, 그룹 권한을 낮추면 같은 그룹의 admin·dev 쓰기까지 사라집니다. 그래서 ACL의 `user:agent-test:r-x`로 계정 하나만 읽기로 제한했습니다.

접근 허용·거부 확인 (각 명령의 대상 디렉토리는 경로에 그대로 표시)

```console
$ sudo -u agent-dev touch /home/agent-admin/agent-app/upload_files/dev_test.txt && echo "dev write OK"
dev write OK
$ sudo -u agent-test ls /home/agent-admin/agent-app/upload_files
dev_test.txt
$ sudo -u agent-test touch /home/agent-admin/agent-app/upload_files/test_write.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/test_write.txt': Permission denied
$ sudo -u agent-test ls /home/agent-admin/agent-app/api_keys
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
$ sudo -u agent-test ls /var/log/agent-app
ls: cannot open directory '/var/log/agent-app': Permission denied
```

### 4-6. 환경 변수와 키 파일

키 파일 (값은 기록하지 않음, 경로 변수 `$K`로만 참조)

```console
$ K=/home/agent-admin/agent-app/api_keys/secret.key
$ echo "<키 값 생략>" | sudo -u agent-admin tee $K > /dev/null
$ sudo chmod 660 $K
$ sudo -u agent-admin ls -l $K
-rw-rw---- 1 agent-admin agent-core 19 Dec 18 04:21 /home/agent-admin/agent-app/api_keys/secret.key
$ sudo -u agent-test cat $K
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
```

환경 변수 4종 (새 셸에서 확인)

```console
$ sudo -iu agent-admin env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
$ sudo -u agent-admin bash -ic 'env | grep AGENT_'
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
```

환경 변수 4종의 용도

| 변수 | 값 | 용도 |
|------|----|------|
| `AGENT_HOME` | `/home/agent-admin/agent-app` | 앱의 기준 디렉토리. 실행 파일이 놓이는 곳 |
| `AGENT_PORT` | `15034` | 앱이 리슨할 포트. 방화벽 허용 포트와 같아야 함 |
| `AGENT_UPLOAD_DIR` | `/home/agent-admin/agent-app/upload_files` | 공용 자료 디렉토리 |
| `AGENT_KEY_PATH` | `/home/agent-admin/agent-app/api_keys` | 키 파일이 든 **디렉토리**(파일 경로가 아님) |

절대 경로로 고정한 이유: 상대 경로는 실행 위치에 따라 가리키는 곳이 달라지므로, `agent-admin`이 어느 셸·위치에서 실행해도 같은 디렉토리를 가리키도록 `/`로 시작하는 경로를 썼습니다. (자세한 설명은 5번 참고)

설정 방식: `/home/agent-admin/.agent_env`에 `export` 4줄을 두고, `.profile`과 `.bashrc`(맨 위)에서 불러옵니다.

### 4-7. 애플리케이션 실행 점검

실행 파일 배치

```console
$ A=/home/agent-admin/agent-app/agent-app-linux-x86
$ sudo mv /tmp/agent-app-linux-x86 $A
$ sudo chown agent-admin:agent-common $A
$ sudo chmod 750 $A
$ sudo -u agent-admin ls -l $A
-rwxr-x--- 1 agent-admin agent-common 6498144 Dec 31  2024 /home/agent-admin/agent-app/agent-app-linux-x86
```

`agent-admin` 계정으로 실행 (환경 변수 4종 전달)

```console
$ sudo -u agent-admin env \
    AGENT_HOME=/home/agent-admin/agent-app \
    AGENT_PORT=15034 \
    AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files \
    AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys \
    /home/agent-admin/agent-app/agent-app-linux-x86
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1003)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [OK]
   ... Log directory is writable: /var/log/agent-app
------------------------------------------------------------
All Boot Checks Passed!
Agent READY
2026-12-18 04:24:03,135 [INFO] [SafetyGuard] Process priority lowered (nice=10).
2026-12-18 04:24:03,135 [INFO] Agent listening at port 15034
```

실행 점검 5단계의 의미와, 실패했을 때 먼저 의심할 곳

| 단계 | 점검 | 통과 근거 (이 서버 출력) | 실패 시 먼저 볼 곳 |
|------|------|--------------------------|--------------------|
| 1/5 | root가 아닌 실행 계정 | `Running as service user 'agent-admin' (uid=1003)` | `sudo -u agent-admin`으로 실행했는가 |
| 2/5 | 환경 변수 4종 | `All required Envs correct` | 4종을 모두 넘겼는가, `AGENT_KEY_PATH`가 디렉토리인가 |
| 3/5 | 키 파일 존재·읽기 | `Verified 'secret.key' with correct key string.` | `api_keys`의 `agent-core` 권한, 홈 디렉토리 통과(x) |
| 4/5 | 포트 15034 사용 가능 | `Port 15034 is available.` | 이전 앱이 아직 떠 있는가(`ss -tlnH \| grep 15034`) |
| 5/5 | 로그 디렉토리 쓰기 | `Log directory is writable: /var/log/agent-app` | `/var/log/agent-app`이 `agent-core`, `2770`인가 |

앞 단계에서 멈추면 뒤 단계는 실행되지 않으므로, 멈춘 번호가 곧 다시 볼 요구사항을 알려 줍니다.

실행 중인 앱 확인 (다른 창에서)

```console
$ ss -tlnH | grep 15034
LISTEN 0      1      0.0.0.0:15034 0.0.0.0:*
$ ps -u agent-admin
    PID TTY          TIME CMD
   4931 pts/3    00:00:00 agent-app-linux
   4932 pts/3    00:00:35 agent-app-linux
```

## 5. 선택한 이유

### 방화벽 도구로 UFW를 선택한 이유

컨테이너에서는 firewalld가 기본 설정으로 규칙을 적용하지 못해 서지 않는 반면, UFW는 `NET_ADMIN` 권한만 있으면 컨테이너에서도 동작하고 `allow 포트/tcp` 한 줄로 규칙을 만들 수 있습니다. 실제로 `practice` 컨테이너에서 UFW가 규칙 추가, 활성화, 삭제까지 정상 동작했습니다.

### 경로를 절대 경로로 적은 이유

상대 경로는 명령을 실행하는 위치에 따라 가리키는 곳이 달라집니다. 앱은 `agent-admin` 계정, 새 셸, 다른 작업 디렉토리에서 실행될 수 있으므로 어디서 실행해도 같은 파일과 디렉토리를 가리키도록 모든 경로를 `/`로 시작하는 절대 경로로 고정했습니다.

### 키 값을 기록에서 제외한 이유

수행 내역서와 명령어 기록은 GitHub 저장소로 공개·공유되는 문서입니다. 키 값이 한 번이라도 기록되면 저장소 이력에 계속 남아 회수하기 어렵습니다. 키 파일과 로그 디렉토리는 같은 최소 권한 원칙으로 `agent-core` 그룹에만 열고(접근 제한), 키 값은 문서에도 남기지 않아(기록 제한) 두 겹으로 보호합니다. 그래서 값은 적지 않고 경로 변수(`$K`)와 `ls -l` 권한 출력으로만 "파일이 있고 핵심 그룹만 접근 가능하다"는 것을 증명했습니다. (이번 값은 실습용 시험 값이지만 운영에서도 같은 방식으로 다룹니다.)

## 6. 체크리스트

- [x] SSH 포트 설정과 리슨 확인 출력, root 원격 로그인 차단 확인 출력 → 4-2
- [x] 방화벽 활성과 허용 포트 2개 확인 출력 → 4-3
- [x] 계정 3개와 그룹 2개의 소속 확인 출력 (agent-admin이 핵심 그룹에 속한 것 포함) → 4-4
- [x] 공용 자료 디렉토리(`upload_files`) 접근 허용 화면 → 4-5
- [x] 핵심 그룹에 속하지 않은 계정이 키 파일 디렉토리와 로그 디렉토리에 접근해 거부된 화면 → 4-5
- [x] 공용 자료 디렉토리(`upload_files`)의 접근 제어 목록 설정과 확인 출력 → 4-5
- [x] 키 파일과 로그 디렉토리가 핵심 그룹으로 제한된 것을 확인한 출력 → 4-5, 4-6
- [x] 완료 조건 ①: 일반 계정 실행, 점검 5단계 통과, `Agent READY`, 15034 리슨 → 4-7
