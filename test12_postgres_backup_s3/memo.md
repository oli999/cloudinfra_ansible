
<img src="">

## terraform apply 해서 생성된 정보 확인

<img src="./images/image02.png">

```bash

# secret key 의 내용을 명령어를 통해서 확인해야 한다.
terraform output -raw backup_iam_secret_key

# 아래 3 가지 정보를 메모해 둔다.
# secret key : my secret key
# access key : my access key
# bucket name : my bucket name

```

## MobaXterm 으로 DB 서버(172.16.1.201) 에 접속해서 aws cli 설치 및 자격증명 등록

```bash
# user1 의 home 폴더에서 작업한다

# 1. 최신 V2 설치 파일 다운로드
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

# 2. 압축 해제 도구 설치 및 압축 풀기
sudo yum -y install unzip
unzip awscliv2.zip

# 3. 설치 스크립트 실행 (격리된 환경으로 깔끔하게 설치됨)
sudo ./aws/install

# 4. 정상 설치(버전 2) 확인
aws --version

#Rocky Linux의 sudo 기본 보안 경로(secure_path)는 /sbin:/bin:/usr/sbin:/usr/bin으로 고정되어 있어 /usr/local/bin이 제외됩니다. /usr/bin/aws로 심볼릭 링크를 생성하면 sudo -i -u postgres와 cron 모두에서 aws를 바로 인식합니다.
sudo ln -s /usr/local/bin/aws /usr/bin/aws
sudo -i -u postgres aws configure
# Terraform output으로 확인한 Access Key, Secret Key, 리전(ap-northeast-2) 입력, output 은 json 입력
```

## DB 서버(172.16.1.201) 에 s3 로  업로드 하는 백업 스크립트를 만들어둔다. 

```bash
sudo tee /usr/local/bin/pg_s3_backup.sh > /dev/null << 'EOF'
#!/bin/bash
set -euo pipefail

# 본인의 bucket 이름을 여기에 작성한다 
BUCKET_NAME="버킷이름"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="/tmp/all_backup_${TIMESTAMP}.sql.gz"

TELEGRAM_TOKEN="토큰"
TELEGRAM_CHAT_ID="아이디"

# 텔레그램 메세지 전송함수 
send_telegram(){
    # 함수에 전달되는 문자열을 msg 라는 지역변수에 담기
    local msg="$1"
    curl -fsS -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
        --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
        --data-urlencode "text=${msg}" > /dev/null || true
}

# 에러가 났을때 실행되는 함수
on_error(){
    local exit_code=$?
    send_telegram "[PostgreSQL 백업 실패]"
    # 종료하기
    exit "${exit_code}"
}

# 에러가 발생했을때 on_error 함수를 호출하면서 LineNumber 를 전달하도록 한다
# try~catch 와 비슷한 역활
trap  'on_error $LINENO' ERR

# 1. 클러스터 전체 덤프 및 즉시 gzip 압축
pg_dumpall | gzip > "${BACKUP_FILE}"

# 2. S3 날짜별 폴더 경로로 업로드
aws s3 cp "${BACKUP_FILE}" "s3://${BUCKET_NAME}/daily/all_backup_${TIMESTAMP}.sql.gz"

# 3. 로컬 임시 파일 정리
rm -f "${BACKUP_FILE}"

# 4. 성공 알림 전송
send_telegram "[PostgreSQL 백업 성공]"

EOF

sudo chmod 755 /usr/local/bin/pg_s3_backup.sh

```

## cron 으로 등록하기 전에 수동으로 테스트 (DB 서버에서 실행)

```bash
# postgres 계정으로 전환해서 pg_s3_backup.sh 파일을 실행해서 백업파일이 s3 에 업로드 되었는지 확인한다
sudo -i -u postgres /usr/local/bin/pg_s3_backup.sh 

# 명령어로 확인 할수도 있다.  s3://버킷의이름/daily/
sudo -i -u postgres aws s3 ls s3://pg-backup-47f79567/daily/
```

## 백업 shell script 를 cron 으로 등록하는 코드

```bash
# 매일 새벽 2시에 pg_s3_backup.sh 를 실행하고 결과를  xxx.log 파일로 기록하기

sudo crontab -u postgres -e
# 아래 한 줄 추가 후 저장
0 2 * * * /usr/local/bin/pg_s3_backup.sh >> /var/lib/pgsql/pg_s3_backup.log 2>&1

```
## crontab 사용법 정리
sudo crontab -u postgres -l 등록된 크론탭 목록 조회가장 자주 쓰는 확인 명령어
sudo crontab -u postgres -e 크론탭 편집기 열기 (vi)저장(:wq) 시 자동 문법 검사 후 반영
sudo crontab -u postgres -r 등록된 크론탭 전체 삭제확인 창 없이 즉시 삭제되므로 주의
sudo crontab -u postgres -ri 삭제 전 확인(y/n) 후 삭제실수 방지를 위해 -r 대신 권장


## Telegram 에 알림 메세지 띄우는 방법

```bash

TELEGRAM_TOKEN="9251847573:AAHtc-OxMxd5Ab0QrmWYWpo8a3IW25DEguw"
TELEGRAM_CHAT_ID="8657291983"
msg="안녕 나야~"
curl -fsS -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
              --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
              --data-urlencode "text=${msg}" > /dev/null || true
```