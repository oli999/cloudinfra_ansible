
<img src="">

## terraform apply 해서 생성된 정보 확인

<img src="./images/image02.png">

```bash

# secret key 의 내용을 명령어를 통해서 확인해야 한다.
terraform output -raw backup_iam_secret_key

# 아래 3 가지 정보를 메모해 둔다.
# secret key : 08y/GXst8+
# access key : AKIAV2XPFYWZ3GILVZWV
# bucket name : pg-backup-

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
BUCKET_NAME="pg-backup-"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="/tmp/all_backup_${TIMESTAMP}.sql.gz"

# 1. 클러스터 전체 덤프 및 즉시 gzip 압축
pg_dumpall | gzip > "${BACKUP_FILE}"

# 2. S3 날짜별 폴더 경로로 업로드
aws s3 cp "${BACKUP_FILE}" "s3://${BUCKET_NAME}/daily/all_backup_${TIMESTAMP}.sql.gz"

# 3. 로컬 임시 파일 정리
rm -f "${BACKUP_FILE}"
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

## Telegram 에 알림 메세지 띄우는 방법

```bash

TELEGRAM_TOKEN="토큰"
TELEGRAM_CHAT_ID="쳇팅방 아이디"
msg="띄울 메세지 내용"

curl -fsS -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
              --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
              --data-urlencode "text=${msg}" > /dev/null || true
```