---
title: "Ansible로 보안 점검 자동화하기 (2) ad-hoc 버전 수집과 플레이북 SSH 설정 점검"
date: 2026-12-20 14:10:00 +0900
categories: [보안 자동화, Ansible]
tags: [ansible, automation, ssh, hardening, isms-p]
---

[1편](/posts/ansible-security-automation-1/)에서 실습 환경을 만들었습니다. 이번 글에서는 **명령 한 줄로 전 서버의 버전을 수집**하고, **플레이북과 `--check` 모드로 서버를 바꾸지 않고 SSH 설정을 점검**합니다.

## 1. ad-hoc: 명령 한 줄로 전 서버에

```bash
ansible [대상] -m [모듈] -a "[인자]"
```

```bash
ansible all -a "uname -r" -o                                    # 커널
ansible all -a "openssl version" -o                             # OpenSSL
ansible all -m shell -a "dpkg -l openssh-server | tail -1"      # 패키지 (RHEL은 rpm -q)
ansible 'web:!web02' -a "uname -r" -o                           # web 그룹 중 web02 빼고
```

`-o`는 서버당 한 줄로 출력해서 엑셀에 붙이기 좋습니다.

### command vs shell: bash를 거치느냐

```
command ──(bash 안 거침, 글자 그대로)──────────▶ 프로그램   uname -r
shell   ──▶ bash가 | > && * 해석 ──────────────▶ 프로그램   dpkg -l | grep ssh
```

`command`로 `dpkg -l | grep ssh`를 실행하면 `|`를 옵션으로 오해해서 에러가 납니다. 그렇다고 전부 `shell`로 쓰면 안 됩니다. bash는 의도하지 않은 기호(`;` 등)까지 해석하기 때문에, 외부에서 들어온 값이 섞이면 **명령 주입**이 될 수 있습니다. 기본은 `command`, 기호가 꼭 필요할 때만 `shell`입니다.

### 함정: command의 CHANGED는 서버가 바뀌었다는 뜻이 아니다

```
db01 | CHANGED | rc=0 | (stdout) 7.0.0-48-generic
```

`uname -r`은 읽기만 하는데 노란색 `CHANGED`가 뜹니다. `command` 모듈은 자기가 실행한 명령이 서버를 바꿨는지 **판단할 수 없어서** 무조건 `CHANGED`로 보고합니다.

```
                     실제로 바뀜?   command 결과
uname -r             X              CHANGED
touch /tmp/test.txt  O              CHANGED
```

조회 성공 여부는 `rc=0`으로 봐야 합니다. (3편에서 `changed_when: false`로 해결합니다.)

### 함정: SUCCESS ≠ 원하는 데이터를 얻었다

```bash
ansible all -m setup -a "filter=ansilbe_distribution*"    # 오타
```

`ansible`을 `ansilbe`로 잘못 쳤는데 결과는 초록색 `SUCCESS`였습니다. 필터에 맞는 게 없어서 빈 결과를 돌려줬을 뿐, 실행 자체는 성공했기 때문입니다. **자동 점검에서 이런 실수가 있으면 매달 성공으로 찍히는데 아무것도 수집되지 않는** 상태가 됩니다. 결과 파일은 처음 만들 때 꼭 눈으로 확인해야 합니다.

### 결과를 파일로

```bash
mkdir -p result
ansible all -a "openssl version" -o > result/openssl_$(date +%F).txt   # 보고용 요약
ansible all -m setup -a "filter=ansible_distribution*" --tree result/os_$(date +%F)   # 서버별 JSON 원본
```

| | `-o > 파일` | `--tree` |
|---|---|---|
| 형태 | 텍스트 한 파일 | 서버별 JSON |
| 장점 | 사람이 읽기 쉬움 | 구조화된 원본, 가공 쉬움 |
| 증적 용도 | 보고용 요약 | 원본 보관 |

## 2. 플레이북: 점검 기준을 문서로

ad-hoc 한 줄이 플레이북의 작업 하나가 됩니다.

```
ansible web -m apt -a "name=tree state=present" -b
        ───    ───    ──────────────────────────  ──
        hosts  모듈    모듈 인자                    become
```

```yaml
---
- name: 첫 플레이북
  hosts: web
  become: true
  tasks:
    - name: tree 패키지 설치
      apt:
        name: tree
        state: present
```

`state`가 멱등성의 핵심입니다. "설치해라"가 아니라 **"설치된 상태여야 한다"**를 적습니다.

| 모듈 | state |
|---|---|
| `apt` | `present`(있어야 함) / `absent`(없어야 함) / `latest` |
| `user` | `present` / `absent` (퇴사자 계정 없어야 함) |
| `service` | `started` / `stopped` (+ 재부팅 후 자동 시작은 `enabled`) |

### PLAY RECAP 읽기

```
web01 : ok=5  changed=2  unreachable=0  failed=0  skipped=0
```

`ok`에는 `changed`도 포함됩니다. `ok=5`는 성공한 작업 전체, `changed=2`는 그중 실제로 바꾼 것입니다. 같은 플레이북을 서버 두 대에 돌렸는데, 이미 패키지가 설치되어 있던 서버만 `ok`로 나오는 걸 보면 멱등성이 실제로 체감됩니다.

## 3. SSH 기준 설정 점검

```yaml
---
- name: SSH 기준 설정 점검
  hosts: all
  become: true

  tasks:
    - name: "SSH-01 root 원격접속 차단 (PermitRootLogin no)"
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PermitRootLogin'
        line: 'PermitRootLogin no'
      notify: restart ssh

  handlers:
    - name: restart ssh
      service:
        name: ssh
        state: restarted
```

### lineinfile = 메모장의 "찾아 바꾸기"

`regexp`로 찾아서 `line`으로 바꾸고, 못 찾으면 파일 끝에 추가합니다.

```
^#?PermitRootLogin
│ │ └── PermitRootLogin 이라는 글자
│ └──── #이 있어도 되고 없어도 됨
└────── 줄의 맨 앞
```

| 원래 줄 | 결과 |
|---|---|
| `#PermitRootLogin prohibit-password` | → `PermitRootLogin no` (changed) |
| `PermitRootLogin yes` | → `PermitRootLogin no` (changed) |
| `PermitRootLogin no` | 그대로 (ok) |

### handlers: 바뀌었을 때만 재시작

SSH는 시작할 때만 설정을 읽으니 바꾸면 재시작해야 합니다. 하지만 **안 바뀌었는데 매번 재시작**하면 두 가지 문제가 생깁니다.

- 정기 점검 때마다 전 서버 SSH가 재시작되어 접속 세션이 끊길 수 있음
- 재시작이 매번 `changed`로 찍혀서 **진짜 설정 변경과 구분이 안 됨** → 증적의 의미가 사라짐

`notify`는 작업이 `changed`일 때만 핸들러를 부르고, 여러 작업이 불러도 플레이 끝에서 한 번만 실행됩니다.

## 4. `--check`: 바꾸지 않고 점검만

`--check`는 실제로 바꾸지 않고 **"바꿔야 할 게 있는지"만 확인**합니다. 플레이북의 기준과 서버의 실제 상태를 비교하는 것이라, 이게 곧 설정 점검입니다.

```
플레이북(점검 기준) → --check 비교(서버는 안 바꿈) → ok: 기준대로 / changed: 기준과 다름 = 결함
```

### 설정 변경 탐지 시나리오

누군가 web02의 root 접속을 몰래 열어 둔 상황을 만들었습니다.

```bash
multipass exec web02 -- sudo sed -i 's/^PermitRootLogin no/PermitRootLogin yes/' /etc/ssh/sshd_config
ansible-playbook ssh_baseline.yml --check --diff
```

```
-PermitRootLogin yes
+PermitRootLogin no
changed: [web02]
ok: [web01]
ok: [db01]
```

`--diff`의 `-`는 현재 상태, `+`는 기준에 맞게 바뀔 줄입니다. 이 결과를 보고서 문장으로 옮기면 이렇게 됩니다.

> 정기점검 결과, web02의 `/etc/ssh/sshd_config`에서 `PermitRootLogin`이 `yes`로 설정되어 root 원격접속이 허용되어 있었으며, 기준(`no`)과 달라 결함으로 판정함.

### 점검 → 조치 → 재점검

```bash
ansible-playbook ssh_baseline.yml --check --diff   # 점검: 결함 발견
ansible-playbook ssh_baseline.yml                  # 조치 (승인 후)
ansible-playbook ssh_baseline.yml --check          # 재점검: 전부 ok
```

세 번의 실행 결과가 그대로 **결함 발견 → 조치 → 확인**의 증적이 됩니다. 정기 점검은 `--check`까지만 자동으로 돌리고, 조치는 사람이 결과를 보고 승인한 뒤 실행하는 게 안전합니다.

## 다음 글

지금 플레이북은 Ubuntu 전용(`ssh`)이고, 점검 항목이 늘 때마다 작업을 복붙해야 합니다. 다음 글에서는 **변수·반복·role**로 OS를 자동 판단하고, 점검 기준과 점검 방법을 분리합니다.
