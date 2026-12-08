# DB 백업 실습

## 원본 노드 (172.16.1.201) 에서 전체 백업 실행


```bash

# MobaXterm 으로 접속해서 실행한다
cd /tmp

# postgres 계정으로 pg_dumpall 명령어를 이용해서 all_backup.sql 파일을 얻어낸다
sudo -u postgres pg_dumpall -f /tmp/all_backup.sql

# 내용 확인 
cat /tmp/all_backup.sql

# 백업파일을 신규 노드 (172.16.1.202) 로 전송
scp /tmp/all_backup.sql user1@172.16.1.202:/tmp/all_backup.sql

```

## 신규 노드 (172.16.1.202) 에서 복구 및 검증

```bash

cd /tmp

# 1. 전체 복구 실행
sudo -u postgres psql -d postgres -f /tmp/all_backup.sql

# 2. 복구 되었는지 확인
psql -U scott -d scott_db -h localhost

# 접속해서 SELECT * FROM dept 

```

## 위에서 했던 작업 (백업 + 복구) 를 ansible playbook 으로 만들기 

```bash
# 1. 신규 노드 (172.16.1.202) 에 postgres 제거 
# 2. 172.16.1.202  /tmp/all_backup.sql 파일 삭제 
rm -rf /tmp/all_backup.sql 

# 3. playbook 을 이용해서 172.16.1.201 로 부터 all_backup.sql 파일 생성해서 가져온다
ansible-playbook postgre_backup.yml

# 4. 신규 node 에 172.16.1.202 postgres DB 를 새로 설치한다.

# 5. playbook 을 이용해서 172.16.1.202 에 DB 를 복구한다.


```
