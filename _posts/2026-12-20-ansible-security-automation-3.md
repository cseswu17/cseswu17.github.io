---
title: "Ansible로 보안 점검 자동화하기 (3) 변수·반복·role로 점검 기준과 점검 방법 분리하기"
date: 2026-12-20 13:20:00 +0900
categories: [보안 자동화, Ansible]
tags: [ansible, automation, role, least-privilege, isms-p]
---

[2편](/posts/ansible-security-automation-2/)의 SSH 점검 플레이북에는 한계가 두 가지 있었습니다.

1. Ubuntu 전용이다. RHEL 계열이면 서비스 이름(`ssh` → `sshd`)을 **손으로** 바꿔야 한다
2. 점검 항목이 늘 때마다 작업을 **복붙**해야 한다

이번 글에서는 변수, facts, 반복으로 이 두 가지를 고치고, role로 정리해서 **점검 기준(무엇을)과 점검 방법(어떻게)을 파일 단위로 분리**합니다. 마지막에는 sudo 없이 점검이 되는지도 확인합니다.

## 1. 다섯 가지 도구

| 기능 | 한 줄 뜻 |
|---|---|
| 변수 `vars` | 값에 이름을 붙여 재사용 (`{{ 이름 }}`) |
| facts | 서버가 스스로 알려주는 정보 (OS, 커널, IP) |
| 조건 `when` | 조건이 맞을 때만 실행 |
| 반복 `loop` | 목록의 항목마다 같은 작업 |
| 결과 저장 `register` | 작업 결과를 변수에 담기 |

OS 구분은 `ansible_facts['os_family']`가 편합니다. Ubuntu·Debian은 `Debian`, RHEL·Rocky는 `RedHat`입니다.

> `when`, `changed_when`처럼 **이름에 when이 들어간 칸**은 처음부터 계산하는 칸이라 `{{ }}` 없이 씁니다.
{: .prompt-tip }

## 2. 조회 작업의 두 가지 설정

2편에서 `command`는 항상 `CHANGED`라는 문제가 있었고, `--check` 모드에서는 무엇을 바꿀지 모르는 `command`를 아예 건너뜁니다. 조회 작업에는 이 두 줄을 세트로 붙입니다.

```yaml
- name: OpenSSL 버전 조회
  command: openssl version
  register: ossl
  changed_when: false     # 조회니까 바뀐 것 없음 → 초록 ok
  check_mode: false       # --check 중에도 실제로 실행 (읽기만 하니 안전)
```

비유하면 소방 훈련 날 소화기는 뿌리지 않지만(설정 변경 X) **인원 점검은 진짜로 하는** 것입니다. 바꾸는 작업에 `check_mode: false`를 붙이면 점검하려다 진짜로 바뀌니 조회 작업에만 씁니다.

### 실험: 빼면 어떻게 될까

`check_mode: false`를 지우고 `--check`로 돌려 봤습니다.

```
web01 | Ubuntu 26.04 | kernel 7.0.0-48-generic |  | openssh 1:10.2p1-2ubuntu3.8
                                                 ↑ OpenSSL 칸이 비어 있음
```

조회가 건너뛰어져서 결과가 빈칸이 됐는데, **에러 없이 초록 `ok`로** 끝났습니다. 에러보다 위험한 상황입니다. 정기 점검에서 이걸 빠뜨리면 몇 달 동안 빈 증적이 정상처럼 쌓입니다.

### 함정: when으로 건너뛴 작업도 register는 덮어쓴다

OS별로 작업을 두 개 만들고 **같은 이름**으로 `register`하면, 건너뛴 쪽이 결과를 빈 값으로 덮어씁니다. 이름을 다르게 써야 합니다.

```yaml
- command: dpkg-query -W -f=${Version} openssh-server
  register: ssh_deb                      # Ubuntu용
  when: ansible_facts['os_family'] == 'Debian'

- command: rpm -q --qf %{VERSION}-%{RELEASE} openssh-server
  register: ssh_rh                       # RHEL용 (이름을 다르게!)
  when: ansible_facts['os_family'] == 'RedHat'
```

## 3. 점검 기준을 목록으로, OS는 자동 판단

```yaml
vars:
  ssh_service_name:            # 사전: OS 계열 → 서비스 이름
    Debian: ssh
    RedHat: sshd
  ssh_baseline:                # 목록: 점검 기준
    - { id: "SSH-01", regexp: '^#?PermitRootLogin', line: 'PermitRootLogin no' }
    - { id: "SSH-02", regexp: '^#?PermitEmptyPasswords', line: 'PermitEmptyPasswords no' }
    - { id: "SSH-03", regexp: '^#?MaxAuthTries', line: 'MaxAuthTries 5' }

tasks:
  - name: SSH 기준 설정
    lineinfile:
      path: /etc/ssh/sshd_config
      regexp: "{{ item.regexp }}"
      line: "{{ item.line }}"
    loop: "{{ ssh_baseline }}"
    loop_control:
      label: "{{ item.id }} {{ item.line }}"
    notify: restart ssh

handlers:
  - name: restart ssh
    service:
      name: "{{ ssh_service_name[ansible_facts['os_family']] }}"
      state: restarted
```

- **사전**은 이름표(키)로, **목록**은 순서로 꺼냅니다
- 핸들러는 서버의 `os_family`를 이름표로 사전을 열어서 `ssh`/`sshd`를 고릅니다
- `loop`는 목록에서 하나씩 꺼내 `item`으로 넘깁니다. 풀어 쓰면 같은 작업을 세 번 복붙한 것과 같습니다
- `label`은 결과 화면과 `ansible.log`에 찍히는 이름표입니다. 점검 항목 번호를 넣어 두면 로그에서 `grep "SSH-01"`로 바로 찾을 수 있습니다

```
ok:      [web01] => (item=SSH-01 PermitRootLogin no)
changed: [web01] => (item=SSH-02 PermitEmptyPasswords no)
changed: [web01] => (item=SSH-03 MaxAuthTries 5)
RUNNING HANDLER [restart ssh]
changed: [web01]                     ← 두 항목이 바뀌었지만 재시작은 한 번
```

> PLAY RECAP은 loop를 **작업 1개**로 셉니다. `changed=2`가 "결함 2개"라는 뜻이 아니니, 항목별 결과는 `(item=...)` 줄에서 봐야 합니다.
{: .prompt-warning }

이제 배너 설정 기준이 새로 생겨도 **목록에 한 줄만** 추가하면 됩니다.

```yaml
    - { id: "SSH-04", regexp: '^#?Banner', line: 'Banner /etc/issue.net' }
```

다만 이 설정은 "이 파일을 보여줘라"는 뜻이라 파일 내용도 봐야 합니다. Ubuntu 기본 `/etc/issue.net`에는 `Ubuntu 24.04 LTS`처럼 **OS 버전**이 들어 있어서, 그대로 켜면 경고문 대신 공격자에게 버전을 알려주게 됩니다.

## 4. role: 부품으로 나누고 조립하기

role은 새로운 기능이 아니라 플레이북을 **정해진 폴더에 나눠 담는 방법**입니다.

```
ssh_baseline_v2.yml                     roles/ssh_baseline/
├── vars: ssh_service_name  ──────▶     vars/main.yml      (바꾸면 안 되는 고정값)
├── vars: ssh_baseline      ──────▶     defaults/main.yml  (바꿔도 되는 기준값)
├── tasks:                  ──────▶     tasks/main.yml
└── handlers:               ──────▶     handlers/main.yml
```

```bash
ansible-galaxy init roles/ssh_baseline
ansible-galaxy init roles/version_collect
```

기준값은 **우선순위가 가장 낮은 `defaults`**에 둡니다. 그래야 role을 건드리지 않고 그룹마다 덮어쓸 수 있습니다.

```yaml
# roles/ssh_baseline/defaults/main.yml
ssh_config_path: /etc/ssh/sshd_config
ssh_max_auth_tries: 5
ssh_baseline:
  - { id: "SSH-01", regexp: '^#?PermitRootLogin', line: 'PermitRootLogin no' }
  - { id: "SSH-02", regexp: '^#?PermitEmptyPasswords', line: 'PermitEmptyPasswords no' }
  - { id: "SSH-03", regexp: '^#?MaxAuthTries', line: 'MaxAuthTries {{ ssh_max_auth_tries }}' }
```

조립하는 플레이북은 다섯 줄입니다.

```yaml
# audit.yml
---
- name: 정기 보안점검 (점검만, sudo 없음)
  hosts: all
  roles:
    - version_collect
    - ssh_baseline
```

### 그룹마다 다른 기준: group_vars

"db 서버는 더 엄격하게 `MaxAuthTries 3`"이라는 요구가 오면, role은 그대로 두고 파일 하나만 만듭니다.

```yaml
# group_vars/db.yml
ssh_max_auth_tries: 3
```

파일 이름이 인벤토리의 그룹 이름(`[db]`)과 같으면 Ansible이 자동으로 적용합니다.

```
+MaxAuthTries 3
changed: [db01] => (item=SSH-03 MaxAuthTries 3)     ← group_vars가 defaults를 덮어씀
ok:      [web01] => (item=SSH-03 MaxAuthTries 5)    ← defaults 그대로
```

주의할 점이 두 가지 있습니다.
- 같은 값을 `vars/main.yml`에 넣으면 group_vars보다 우선순위가 높아서 **덮어써지지 않습니다**
- 목록을 group_vars에서 다시 쓰면 **합쳐지지 않고 통째로 대체**됩니다. 특정 그룹에서 항목을 빼는 건 가능하지만, 이후 기본 목록에 항목이 추가돼도 그 그룹에는 자동으로 들어가지 않습니다. 그리고 점검 제외는 운영상 **예외 승인 기록**이 함께 있어야 합니다

## 5. sudo 없이 점검이 되는가

`audit.yml`에는 `become`이 없습니다. 그래도 `--check`로 돌리면:

```
TASK [version_collect : 수집 결과]
  "web01 | Ubuntu 26.04 | kernel 7.0.0-48-generic | OpenSSL 3.5.5 27 Jan 2026 (...) | openssh 1:10.2p1-2ubuntu3.8"
TASK [ssh_baseline : SSH 기준 설정]
  ok: [web01] => (item=SSH-01 PermitRootLogin no)
  ...
web01 : ok=5  changed=0  failed=0  skipped=1
```

버전 수집과 SSH 설정 점검이 **일반 권한만으로** 동작합니다. 1편의 설계 원칙("점검만 한다면 sudo를 주지 않는다")이 실제로 성립하는 걸 확인했습니다.

| 일반 권한으로 가능 | root 필요 |
|---|---|
| OS·커널·패키지 버전 | `/etc/shadow` |
| `/etc/ssh/sshd_config`, `/etc/login.defs` | `/etc/sudoers` |
| `/etc/passwd` (UID 0 계정 확인) | 일부 인증 로그 |
| 서비스 상태, 열린 포트 | 권한 600 설정 파일 |

## 6. 겪은 에러 모음

| 에러 | 원인 | 교훈 |
|---|---|---|
| `Colons in unquoted values must be followed by a non-space character` (9번째 줄) | 8번째 줄은 들여쓰기 0칸, 9번째는 2칸 | **YAML 에러는 표시된 줄보다 위에 원인**이 있는 경우가 많음 |
| `Unsupported parameters for (debug) module: cmsg` | `msg` 오타 | 뒤에 나오는 "쓸 수 있는 옵션 목록"과 비교 |
| `unexpected char '˜'` | 맥에서 `Option+n`으로 `˜`가 섞임 | 보이지 않는 오타는 그 줄을 다시 타이핑 |

## 정리

```
점검 기준 (무엇을)   → defaults/main.yml, group_vars/*.yml
점검 방법 (어떻게)   → tasks/main.yml, handlers/main.yml
조립                 → audit.yml (become 없음 = 최소 권한)
```

기준이 바뀌면 기준 파일만 고치고, git으로 관리하면 **"점검 기준이 언제 누가 바뀌었는지"**까지 남습니다.

## 다음 글

다음 글에서는 이 구조를 실무 시나리오에 적용합니다. **취약점 공지가 나왔을 때 키워드 하나로 전 서버를 확인**해서 패키지, PATH의 실행 파일, 실행 중인 프로세스의 실제 버전까지 보고, 패치 전후를 비교해 증적으로 남기는 플레이북을 만듭니다.
