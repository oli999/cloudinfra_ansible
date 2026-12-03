
## NodeExporter 설치

```bash
# playbook 을 이용해서 설치한다.
ansible-playbook monitor_setup.yml

# 설치가 끝났으면  http://노드의ip:9100 을 웹브라우저에 입력해서 확인해보기
# http://172.16.8.201:9100
```

<img src="./images/image01.png">

## Prometheus 설치 준비 

```bash
# ansible galazy 에서 prometheus collection 을 다운 받아서 설치한다
# collection 에는 여러개의  role 과 module 과 plugin 으로 구성되어 있다
# 따라서 수동 설정 없이 편하게 설치 할수 있다. 
ansible-galaxy collection install prometheus.prometheus
```

## Prometheus 설치

```bash
# playbook 으로 설치
ansible-playbook prometheus_setup.yml

# 설치후에  http://mgmt서버의 ip:9090 
# 을 입력하면 Prometheus 서버로 접속이 가능하다 
http://172.16.8.200:9090

```

<img src="./images/image02.png">

## Grafana 설치

```bash
# 플레이북으로 설치한다
ansible-playbook grafana_setup.yml

# 설치후에 mgmt 서버의 3000 port 웹브라우저로 요청해 보기
http://172.16.8.200:3000

```

<a href="https://docs.google.com/document/d/1_-d7rULESLuG--20mLw2wCuUkhl1h3rklulSWXHkcRE/edit?tab=t.0#bookmark=id.i8pi48uwgt98">실습링크</a>