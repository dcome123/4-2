# 보너스 과제: 방화벽 규칙과 ACL 되돌렸다가 다시 적용

> SSH 포트는 되돌리지 않았습니다. 접속을 잃으면 `docker exec`로만 다시 들어갈 수 있어 연습으로 얻는 것보다 잃는 것이 크기 때문입니다.

## 1. 되돌리기와 재적용 비교표

| 대상 | 되돌리는 명령어 | 다시 적용하는 명령어 | 확인 명령어 |
|------|----------------|---------------------|------------|
| 방화벽 `20022/tcp` | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` | `sudo ufw status verbose` |
| 방화벽 `15034/tcp` | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` | `sudo ufw status verbose` |
| `agent-test` ACL (`upload_files`) | `sudo setfacl -x u:agent-test,d:u:agent-test $U` | `sudo setfacl -m u:agent-test:rx,d:u:agent-test:rx $U` | `sudo getfacl $U` |

`$U` = `/home/agent-admin/agent-app/upload_files`
되돌리는 명령어는 [worklog.md](./worklog.md)의 "되돌리기 절차"에 적어 둔 것과 같습니다.

## 2. 방화벽 규칙

### 되돌리기 전 → 되돌린 후

```console
$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 20022/tcp                  ALLOW IN    Anywhere
[ 2] 15034/tcp                  ALLOW IN    Anywhere
[ 3] 20022/tcp (v6)             ALLOW IN    Anywhere (v6)
[ 4] 15034/tcp (v6)             ALLOW IN    Anywhere (v6)

$ sudo ufw delete allow 20022/tcp
Rule deleted
Rule deleted (v6)
$ sudo ufw delete allow 15034/tcp
Rule deleted
Rule deleted (v6)
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip
```

### 다시 적용한 후

```console
$ sudo ufw allow 20022/tcp
$ sudo ufw allow 15034/tcp
Rule added
Rule added (v6)
Rule added
Rule added (v6)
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

## 3. agent-test ACL

### 되돌리기 전 → 되돌린 후

```console
$ U=/home/agent-admin/agent-app/upload_files
$ sudo getfacl $U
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

$ sudo setfacl -x u:agent-test,d:u:agent-test $U
$ sudo getfacl $U
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::---
```

### 다시 적용한 후

```console
$ sudo setfacl -m u:agent-test:rx,d:u:agent-test:rx $U
$ sudo getfacl $U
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

$ sudo -u agent-test touch $U/test_write2.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/test_write2.txt': Permission denied
```

## 4. 정리

- 되돌린 뒤 ACL 항목이 사라지면 `agent-test`는 `agent-common` 그룹 권한(`rwx`)을 따르게 되고, 다시 적용하면 `agent-test`만 읽기 전용으로 돌아옵니다.
- 방화벽은 규칙이 지워진 동안에도 기본 정책(`deny incoming`)이 유지됐고, 다시 적용하자 원래의 4줄(IPv4/IPv6 각 2개)이 복구됐습니다.
- SSH 설정은 되돌리지 않았으므로, 접속을 잃는 사고 없이 연습할 수 있었습니다.
