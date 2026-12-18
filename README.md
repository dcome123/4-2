# 🔐 서버 보안 실습: 내 서버에 아무나 못 들어오게 문단속하기

서버로 들어오는 길을 필요한 포트 두 개로 줄이고, 관리자·개발자·테스터 역할별로 접근 범위를 나눈 뒤, 그 설정과 확인 명령어를 기록한 미션입니다.

## 📌 1. 미션 소개

🎯 **무엇을 하나요?** SSH 접속 포트를 바꾸고 root 원격 로그인을 막고, 방화벽으로 허용 포트를 `20022`, `15034` 두 개만 열고, 역할별 계정·그룹과 디렉토리 권한(그룹 권한 + ACL)으로 공용 자료와 보안 자료를 나눕니다. 그런 다음 제공된 애플리케이션을 일반 계정으로 실행해 실행 점검 5단계를 통과시킵니다.

🧭 **목적** 서버로 들어오는 길은 필요한 만큼만 열고, 각 역할에는 필요한 만큼만 권한을 주는 **최소 권한 원칙**을 직접 적용해 봅니다.

💡 **왜 필요한가요?** 접속 경로가 열려 있거나 모두가 비밀 키까지 수정할 수 있으면 한 사람의 작은 실수가 서비스 장애로 이어집니다. 개발 서버나 클라우드 인스턴스를 열 때 가장 먼저 점검하는 항목이고, 이후 관제·장애 대응 같은 운영 작업의 기반이 됩니다.

📚 **다루는 개념** SSH 포트 변경·root 차단 · 방화벽(UFW) · 역할 계정·그룹 · sudoers(`visudo -cf`) · 디렉토리 권한 · ACL · 환경 변수·절대 경로 · 키 파일 비노출 · 일반 계정 실행

## 🎓 2. 과제 목표

이 실습을 마치고 아래를 스스로 설명할 수 있습니다.

- 🔐 SSH 포트 변경과 root 원격 접속 차단이 왜 기본 보안인지 설명한다.
  - root는 모든 서버에 있는 계정이라 무차별 대입 공격의 표적이고, 막으면 일반 계정 + `sudo`로 기록이 남습니다. 포트 변경은 스캔을 줄이는 보조 수단입니다.
- 🧱 필요한 포트만 허용하는 방화벽 정책을 구성하고 검증한다.
  - 기본은 전체 차단, 허용 규칙을 **먼저 추가한 뒤** 활성화하고, `ufw status verbose`와 새 접속으로 확인합니다.
- 👥 역할 계정·그룹으로 디렉토리를 나누고, 그룹 권한만으로 안 될 때 ACL을 쓰는 이유를 설명한다.
  - 기본 권한은 소유자/그룹/그 외 세 칸뿐이라 같은 그룹의 `agent-test`만 읽기로 낮출 수 없고, ACL은 계정 하나를 지정해 권한을 더하거나 뺍니다.
- 🌱 환경 변수로 실행 환경을 고정하는 이유와 검증 방법을 설명한다.
  - 고정하지 않으면 실행 위치·셸에 따라 경로와 포트가 달라져 점검이 실패합니다. 새 셸에서 `env | grep AGENT_`로 확인합니다.
- ▶️ 애플리케이션이 일반 계정으로 실행되는 데 필요한 조건을 설명한다.
  - root가 아닌 계정, 환경 변수 4종, 키 파일 읽기 권한, 15034 포트, 로그 디렉토리 쓰기 권한이 모두 맞아야 합니다.

## 📦 3. 최종 결과물

👉 항목을 클릭하면 해당 내용으로 바로 이동합니다.

| 산출물 | 내용 | 바로 가기 |
|--------|------|-----------|
| ✅ 점검 체크리스트 | 항목 / 확인 명령어 / 결과 표 1장 | [docs/worklog.md](./docs/worklog.md#1-점검-표) |
| 🧭 작업 순서 | 실제로 수행한 차례 | [docs/worklog.md](./docs/worklog.md#2-작업-순서) |
| 🛟 되돌리기 절차 | 설정 변경 전에 적어 둔 복구 방법 | [docs/worklog.md](./docs/worklog.md#3-되돌리기-절차) |
| 🔒 SSH 포트·root 차단 | 설정값 + 실제 리슨 + 새 접속 점검 | [docs/worklog.md](./docs/worklog.md#4-2-ssh-접속-보안) |
| 🧱 방화벽 활성·허용 포트 2개 | `ufw status verbose` 출력 | [docs/worklog.md](./docs/worklog.md#4-3-방화벽-정책) |
| 👥 계정 3개·그룹 2개 소속 | `id` 출력, sudoers 문법 검사 | [docs/worklog.md](./docs/worklog.md#4-4-역할-계정과-그룹-sudoers) |
| 📁 디렉토리 권한·ACL·접근 거부 | 허용 화면, 거부 화면, `getfacl` | [docs/worklog.md](./docs/worklog.md#4-5-디렉토리-권한과-acl) |
| 🌱 환경 변수·키 파일 | 새 셸 확인, 키 파일 권한 (키 값 비노출) | [docs/worklog.md](./docs/worklog.md#4-6-환경-변수와-키-파일) |
| ▶️ 실행 점검 5단계 | `Agent READY`, 15034 리슨, 프로세스 2개 | [docs/worklog.md](./docs/worklog.md#4-7-애플리케이션-실행-점검) |
| ✍️ 선택한 이유 | UFW 선택, 절대 경로, 키 값 제외 | [docs/worklog.md](./docs/worklog.md#5-선택한-이유) |
| ☑️ 최종 체크리스트 | 전 항목 통과 | [docs/worklog.md](./docs/worklog.md#6-체크리스트) |
| ⭐ 보너스: 되돌렸다가 다시 적용 | 방화벽 규칙 2개 + ACL, 비교표와 두 시점 출력 | [docs/bonus.md](./docs/bonus.md) |

## 👀 결과 미리보기

문서를 열지 않아도 핵심 결과를 바로 볼 수 있도록 실제 실행 출력을 옮겨 두었습니다.

① SSH 포트와 root 원격 로그인 설정 (설정 파일 값 + 실제 리슨 상태) 🔒

```console
$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
$ ss -tlnH | grep 20022
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
$ ssh -p 20022 -o StrictHostKeyChecking=accept-new learner@localhost whoami   # 새 접속 점검 ✅
learner
$ ssh -p 20022 -o NumberOfPasswordPrompts=1 root@localhost                    # root 원격 로그인 ❌
root@localhost: Permission denied (publickey,password).
```

💡 포트를 `20022`로 바꾸면 기본 포트 22를 노리는 자동 스캔을 피하고, root 원격 로그인을 막으면 공격자가 계정 이름까지 맞혀야 해 무차별 대입의 효과가 줄어듭니다. 그래서 설정값(`sshd -T`)과 실제 리슨(`ss`)을 둘 다 확인했습니다.

② 방화벽 활성, 허용 인바운드 포트 2개 🧱

```console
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

💡 IPv4 규칙 2줄과 IPv6(`(v6)`) 규칙 2줄, 모두 4줄이 허용 포트 둘(20022, 15034)에 대응합니다. 기본 정책은 `deny (incoming)`이라 나머지 포트는 모두 막힙니다.

③ 그룹 소속 확인 (admin·dev는 핵심 그룹 포함, test는 공용 그룹만) 👥

```console
$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-admin
$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-dev
$ sudo useradd -m -s /bin/bash -G agent-common agent-test
$ id agent-admin; id agent-dev; id agent-test
uid=1003(agent-admin) gid=1006(agent-admin) groups=1006(agent-admin),1004(agent-common),1005(agent-core)
uid=1004(agent-dev) gid=1007(agent-dev) groups=1007(agent-dev),1004(agent-common),1005(agent-core)
uid=1005(agent-test) gid=1008(agent-test) groups=1008(agent-test),1004(agent-common)
```

| 계정 | 역할 | agent-common | agent-core | `upload_files` | `api_keys`·`/var/log/agent-app` |
|------|------|:---:|:---:|----------------|--------------------------------|
| agent-admin | 관리자 | ✅ | ✅ | 읽기·쓰기 | 읽기·쓰기 |
| agent-dev | 개발자 | ✅ | ✅ | 읽기·쓰기 | 읽기·쓰기 |
| agent-test | 테스터 | ✅ | ❌ | 읽기만 (ACL) | 접근 불가 |

④ 디렉토리 소유자와 권한 📁

```console
$ sudo -u agent-admin ls -ld /home/agent-admin/agent-app/upload_files /home/agent-admin/agent-app/api_keys
drwxrws--- 2 agent-admin agent-core   4096 Dec 18 04:19 /home/agent-admin/agent-app/api_keys
drwxrws--- 2 agent-admin agent-common 4096 Dec 18 04:19 /home/agent-admin/agent-app/upload_files
$ ls -ld /var/log/agent-app
drwxrws--- 2 agent-admin agent-core 4096 Dec 18 04:19 /var/log/agent-app
```

⑤ `agent-test`만 읽기로 제한한 접근 제어 목록(ACL) 🧾

```console
$ sudo getfacl /home/agent-admin/agent-app/upload_files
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

💡 `agent-test`도 `agent-common` 소속이라 그룹 권한(`rwx`)을 따르므로, 그룹 권한을 낮추면 admin·dev의 쓰기까지 사라집니다. 그래서 `user:agent-test:r-x` 항목으로 계정 하나만 읽기로 제한했습니다.

⑥ 계정별 접근 결과: 허용 ✅ → 거부 ❌

```console
$ sudo -u agent-dev touch /home/agent-admin/agent-app/upload_files/dev_test.txt && echo "dev write OK"   # ✅ upload_files 쓰기 (agent-dev)
dev write OK
$ sudo -u agent-test ls /home/agent-admin/agent-app/upload_files   # ✅ upload_files 읽기 (agent-test)
dev_test.txt
$ sudo -u agent-test touch /home/agent-admin/agent-app/upload_files/test_write.txt   # ❌ upload_files 쓰기 (agent-test)
touch: cannot touch '/home/agent-admin/agent-app/upload_files/test_write.txt': Permission denied
$ sudo -u agent-test ls /home/agent-admin/agent-app/api_keys   # ❌ api_keys 목록 (agent-test)
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
$ sudo -u agent-test ls /var/log/agent-app   # ❌ 로그 디렉토리 목록 (agent-test)
ls: cannot open directory '/var/log/agent-app': Permission denied
$ sudo -u agent-test cat /home/agent-admin/agent-app/api_keys/secret.key   # ❌ 키 파일 읽기 (agent-test)
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
```

⑦ 키 파일 권한 (값은 기록하지 않음) 🔑

```console
$ sudo -u agent-admin ls -l /home/agent-admin/agent-app/api_keys/secret.key
-rw-rw---- 1 agent-admin agent-core 19 Dec 18 04:21 /home/agent-admin/agent-app/api_keys/secret.key
```

💡 키 파일과 로그 디렉토리는 같은 **최소 권한 원칙**으로 `agent-core`에만 열었고, 키 값은 문서에도 남기지 않았습니다.

⑧ 새 셸에서 환경 변수 4종 확인 🌱

```console
$ sudo -iu agent-admin env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
```

⑨ 일반 계정(`agent-admin`)으로 실행해 점검 5단계 통과 ▶️

```console
$ sudo -u agent-admin env AGENT_HOME=/home/agent-admin/agent-app AGENT_PORT=15034 \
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
```

⑨-1 점검 5단계: 무엇을 보고, 실패하면 어디를 볼까 🔎

| 단계 | 점검 | 실패 시 먼저 볼 곳 |
|------|------|--------------------|
| 1/5 | root가 아닌 실행 계정 | `sudo -u agent-admin`으로 실행했는가 |
| 2/5 | 환경 변수 4종 | 4종을 모두 넘겼는가, `AGENT_KEY_PATH`가 디렉토리인가 |
| 3/5 | 키 파일 존재·읽기 | `api_keys`의 `agent-core` 권한, 홈 디렉토리 통과(x) |
| 4/5 | 포트 15034 사용 가능 | 이전 앱이 아직 떠 있는가 |
| 5/5 | 로그 디렉토리 쓰기 | `/var/log/agent-app`이 `agent-core`, `2770`인가 |

⑩ 지정 포트 리슨과 프로세스 2개 ⚙️

```console
$ ss -tlnH | grep 15034
LISTEN 0      1      0.0.0.0:15034 0.0.0.0:*
$ ps -u agent-admin
    PID TTY          TIME CMD
   4931 pts/3    00:00:00 agent-app-linux
   4932 pts/3    00:00:35 agent-app-linux
```

## 🛠️ 4. 기능 요구 사항

| 요구사항 | 한 일 | 확인할 곳 |
|----------|-------|-----------|
| 🔒 SSH 접속 보안 | 포트를 `20022`로 변경, root 원격 로그인 차단. 변경 전 백업과 `sshd -t` 검사, 설정값과 리슨 상태를 모두 확인하고 새 접속으로 점검 | [worklog 4-2](./docs/worklog.md#4-2-ssh-접속-보안) |
| 🧱 방화벽 정책 | UFW 선택. `20022/tcp`, `15034/tcp` 허용 규칙을 **먼저 추가한 뒤** 활성화, 허용 포트 2개뿐인 것 확인 | [worklog 4-3](./docs/worklog.md#4-3-방화벽-정책) |
| 👤 역할 계정과 그룹 | `agent-admin`·`agent-dev`·`agent-test`, `agent-common`·`agent-core` 생성. `agent-admin`이 암호 없이 `sudo ufw status`만 쓰는 sudoers 한 줄과 `visudo -cf` 검사 | [worklog 4-4](./docs/worklog.md#4-4-역할-계정과-그룹-sudoers) |
| 📁 디렉토리 권한 분리 | `upload_files`는 공용 그룹, `api_keys`·`/var/log/agent-app`은 핵심 그룹(2770). `agent-test`만 `upload_files` 읽기로 제한(`setfacl`/`getfacl`, 기본 ACL 포함). 그룹 밖 계정 거부 확인 | [worklog 4-5](./docs/worklog.md#4-5-디렉토리-권한과-acl) |
| 🌱 환경 변수와 키 파일 | `AGENT_HOME`·`AGENT_PORT`·`AGENT_UPLOAD_DIR`·`AGENT_KEY_PATH`를 절대 경로로 고정(새 셸에서도 읽힘). 키 파일은 핵심 그룹까지만, 키 값은 기록 제외 | [worklog 4-6](./docs/worklog.md#4-6-환경-변수와-키-파일) |
| ▶️ 애플리케이션 실행 점검 | `agent-admin`으로 직접 실행해 5단계 통과, `Agent READY`, `0.0.0.0:15034` 리슨, 프로세스 2개 확인 | [worklog 4-7](./docs/worklog.md#4-7-애플리케이션-실행-점검) |
| 📝 수행 내역서 | 항목마다 확인 명령어를 적은 표, 실제 수행 순서, 되돌리기 절차, 체크리스트 | [docs/worklog.md](./docs/worklog.md) |

### 🛟 되돌리기 절차 (설정 변경 전에 기록)

```
[SSH 되돌리기]   sudo cp -a /etc/ssh/sshd_config.bak /etc/ssh/sshd_config → sudo sshd -t → sshd 재시작
[접속을 잃었을 때] Windows에서 docker exec -it -u root practice bash 로 진입해 위 절차 수행
[방화벽 되돌리기] sudo ufw disable (규칙 제거: sudo ufw delete allow 20022/tcp, 15034/tcp)
[ACL 되돌리기]   sudo setfacl -x u:agent-test,d:u:agent-test /home/agent-admin/agent-app/upload_files
```

접속을 잃었을 때는 ① `docker exec -it -u root practice bash`로 진입 → ② 설정 파일 복구 → ③ `sshd -t` → ④ sshd 재시작 → ⑤ 방화벽 정리 순서로 복구합니다. 자세한 순서는 [worklog 3](./docs/worklog.md#3-되돌리기-절차)에 있습니다.

## ⭐ 5. 보너스 과제

**과제 내용**

방화벽 허용 규칙 2개와 `agent-test` ACL을 실제로 되돌렸다가 다시 적용하고, 설정마다 명령어를 비교하는 표를 정리한다. SSH 포트는 접속을 잃을 위험이 있어 되돌리지 않는다.

**결과** (자세한 실행 원문은 [docs/bonus.md](./docs/bonus.md))

| 대상 | 되돌리는 명령어 | 다시 적용하는 명령어 | 되돌린 후 → 다시 적용한 후 |
|------|----------------|---------------------|----------------------------|
| 🧱 방화벽 `20022/tcp` | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` | ❌ 허용 규칙 없음 → ✅ 규칙 복구 |
| 🧱 방화벽 `15034/tcp` | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` | ❌ 허용 규칙 없음 → ✅ 규칙 복구 |
| 🧾 `agent-test` ACL | `sudo setfacl -x u:agent-test,d:u:agent-test $U` | `sudo setfacl -m u:agent-test:rx,d:u:agent-test:rx $U` | ❌ `agent-test` 항목 없음 → ✅ `user:agent-test:r-x` 복구 |

💡 **한 줄 해석:** 되돌리면 방화벽은 허용 규칙만 사라지고 기본 차단(`deny incoming`)은 유지되며, ACL은 `agent-test`가 그룹 권한(`rwx`)을 따르다가, 다시 적용하면 읽기 전용(`r-x`)으로 돌아옵니다. (`$U` = `/home/agent-admin/agent-app/upload_files`)

## 💻 6. 개발 환경

- 🐳 Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너(이름 `practice`), x86_64 → `agent-app-linux-x86` 사용
- 👤 sudo를 쓸 수 있는 일반 계정 `learner`(역할 그룹 미소속)로 모든 작업을 진행했고, 관리자 권한이 필요한 경우에만 `sudo`를 사용했습니다. root로 작업하지 않았습니다.
- 🌐 SSH `20022`, 애플리케이션 `15034`, `--cap-add NET_ADMIN`과 호스트 포트 매핑 설정, 방화벽은 UFW
- 📁 기준 디렉토리 `/home/agent-admin/agent-app`, 만든 계정 `agent-admin`·`agent-dev`·`agent-test`, 그룹 `agent-common`·`agent-core`
- 📝 명령어와 출력은 스크린샷이 아니라 텍스트 원문이며, 키 값·비밀번호·키 파일은 저장소에 포함하지 않았습니다.
